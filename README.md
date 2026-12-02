# Facter SDK para PHP

[![Packagist](https://img.shields.io/packagist/v/georgesks/facter-sdk-php.svg)](https://packagist.org/packages/georgesks/facter-sdk-php)
[![PHP](https://img.shields.io/packagist/php-v/georgesks/facter-sdk-php.svg)](https://packagist.org/packages/georgesks/facter-sdk-php)
[![License](https://img.shields.io/packagist/l/georgesks/facter-sdk-php.svg)](LICENSE)

SDK oficial en PHP para el **API Externo de Facter**: timbra CFDI 4.0 (Ingreso,
Egreso, Traslado y Pagos 2.0, con Carta Porte 3.1, Impuestos Locales y
complementos de concepto), administra emisores, cancela y descarga acuses,
consulta tu saldo de timbres y recibe webhooks — todo con la infraestructura de
timbrado de Facter.

📚 **Documentación interactiva del API:** <https://v2.facter.com.mx/developers>

> El SDK se genera desde la especificación OpenAPI oficial. No contiene lógica de
> negocio ni secretos: es un cliente HTTP tipado sobre el contrato público.

---

## Instalación

```bash
composer require georgesks/facter-sdk-php
```

**Requisitos:** PHP 7.4+ u 8.x, extensiones `ext-json` y `ext-curl`. Guzzle se
instala como dependencia.

---

## Ambientes

> **El ambiente es el host.** Una API key de **Demo** solo funciona contra
> `demo.facter.com.mx`; una de **Producción** solo contra `v2.facter.com.mx`. No
> son intercambiables. Empieza siempre en Demo (timbra contra el sandbox del SAT,
> **sin cobro real**).

| Ambiente | Host | Cobro |
|---|---|---|
| `Environment::DEMO` | `demo.facter.com.mx` | No (sandbox) |
| `Environment::LIVE` | `v2.facter.com.mx` | Sí (consume timbres) |

---

## Inicio rápido

```php
<?php
require 'vendor/autoload.php';

use Facter\Sdk\Configuration;
use Facter\Sdk\Environment;
use Facter\Sdk\Api\CFDIsApi;
use Facter\Sdk\Model\StampRequest;
use Facter\Sdk\Idempotency;
use GuzzleHttp\Client;

// 1. Configura tu key y el ambiente (empieza en DEMO).
$config = Configuration::getDefaultConfiguration()
    ->setAccessToken(getenv('FACTER_API_KEY'))          // fct_live_xxx
    ->setHost(Environment::baseUrl(Environment::DEMO));

$cfdis = new CFDIsApi(new Client(), $config);

// 2. Arma el comprobante (JSON canónico CFDI 4.0).
$req = new StampRequest([
    'emisor_rfc'  => 'EKU9003173C9',
    'external_ref'=> 'FACTURA-2026-00042',   // tu folio interno (opcional)
    'cfdi'        => [ /* ...comprobante CFDI 4.0... */ ],
]);

// 3. Timbra. La clave de idempotencia evita doble cobro ante reintentos.
$idempotencyKey = Idempotency::newKey();

try {
    $resp = $cfdis->stampCfdi($idempotencyKey, $req);
    echo "Timbrado UUID: " . $resp->getData()->getUuid() . PHP_EOL;
} catch (\Facter\Sdk\ApiException $e) {
    $error = json_decode($e->getResponseBody(), true);
    fwrite(STDERR, "Error {$e->getCode()}: {$error['error']['code']}\n");
}
```

> La estructura completa del `cfdi` (el JSON canónico CFDI 4.0) está documentada,
> con ejemplos verificados, en el portal: <https://v2.facter.com.mx/developers>.

---

## Idempotencia (timbrar = dinero)

Timbrar consume un timbre. El API exige `Idempotency-Key` en los mutadores para
garantizar consumo **exactamente una vez**. El SDK te da claves seguras:

```php
use Facter\Sdk\Idempotency;

$key = Idempotency::newKey();                          // UUID v4 aleatorio
$key = Idempotency::fromReference('FACTURA-2026-42');  // determinista por folio
```

**Regla:** una clave por intento lógico. Si reintentas el **mismo** CFDI tras un
timeout, **reusa la misma clave** — el API hace *replay* de la respuesta original
en vez de timbrar otra vez.

---

## Reintentos automáticos (respetan `Retry-After`)

Monta el middleware incluido para reintentar de forma segura `429 RATE_LIMITED`,
`409 IDEMPOTENCY_IN_FLIGHT` y errores de red, respetando el header `Retry-After`:

```php
use Facter\Sdk\Http\RetryMiddleware;
use GuzzleHttp\HandlerStack;
use GuzzleHttp\Client;

$stack = HandlerStack::create();
$stack->push(RetryMiddleware::create());          // 3 reintentos por default

$cfdis = new CFDIsApi(new Client(['handler' => $stack]), $config);
```

Nunca reintenta errores de negocio (402 sin saldo, 422 validación) — reintentar
no cambiaría el resultado.

---

## Validar sin timbrar (dry-run)

Verifica estructura, aritmética y catálogos SAT **sin** consumir timbre ni
requerir idempotencia:

```php
$resultado = $cfdis->validateCfdi($req);
```

---

## Tipos de comprobante y complementos

| Tipo | Notas |
|---|---|
| **I** Ingreso | Admite Carta Porte, Impuestos Locales y complementos de concepto. |
| **E** Egreso / Nota de crédito | `CfdiRelacionados` obligatorio (`TipoRelacion` 01–07). |
| **T** Traslado | `SubTotal` y `Total` en 0, sin impuestos ni forma/método de pago; Carta Porte opcional. |
| **P** Pagos 2.0 | Complemento `Pagos`. |

Nómina (**N**) aún no está soportada (`422 UNSUPPORTED_COMPROBANTE_TYPE`).

**Complementos del comprobante** (en `Complemento`):

```php
use Facter\Sdk\Model\Complemento;
use Facter\Sdk\Model\CartaPorte31;
use Facter\Sdk\Model\CcpMercancias;
use Facter\Sdk\Model\ImpuestosLocales10;
use Facter\Sdk\Model\ImpuestosLocales10TrasladosLocalesInner;

$complemento = new Complemento([
    // Carta Porte 3.1: si omites IdCCP, Facter lo genera.
    'carta_porte' => new CartaPorte31([
        'version'           => '3.1',
        'transp_internac'   => 'No',
        'ubicaciones'       => [ /* CcpUbicacion ... */ ],
        'mercancias'        => new CcpMercancias([ /* ... */ ]),
        'figura_transporte' => [ /* CcpFigura ... */ ],
    ]),
    // Impuestos Locales 1.0 (ISH, cedulares...). El Total del comprobante los incluye.
    'impuestos_locales' => new ImpuestosLocales10([
        'version'             => '1.0',
        'totalde_retenciones' => '0.00',
        'totalde_traslados'   => '30.00',
        'traslados_locales'   => [new ImpuestosLocales10TrasladosLocalesInner([
            'imp_loc_trasladado' => 'ISH',
            'tasade_traslado'    => '3.00',
            'importe'            => '30.00',
        ])],
    ]),
]);

// Al timbrar con Carta Porte, la respuesta trae el IdCCP asignado:
$idCcp = $resp->getData()->getCartaPorte()->getIdCcp();
```

**Complementos de concepto** (en cada `Concepto`): `cuenta_predial`
(`CuentaPredial`, arrendamiento), `inst_educativas` (`InstEducativas10`,
colegiaturas IEDU) e `hidro_y_petro` (`HidroYPetro10`, combustibles).

> Las retenciones **a nivel comprobante** usan `RetencionComprobante` (solo
> `Impuesto` e `Importe`); las de cada concepto siguen usando `Retencion`.

---

## Webhooks: verifica la firma

Facter firma cada webhook con HMAC-SHA256. **Siempre** verifica antes de confiar
en el payload:

```php
use Facter\Sdk\Webhook;

$raw    = file_get_contents('php://input');
$sigHdr = $_SERVER['HTTP_X_FACTER_SIGNATURE'] ?? '';

if (!Webhook::verifySignature($raw, $sigHdr, getenv('FACTER_WEBHOOK_SECRET'))) {
    http_response_code(401);
    exit;
}

$evento = json_decode($raw, true);   // cfdi.timbrado, cfdi.cancelado, ...
```

---

## Logo y formato del PDF del emisor

El PDF de cada CFDI (`$cfdis->getCfdiPdf($uuid)`) sale con el logo y el formato
de su emisor. Configúralos por emisor; aplican también a los CFDI ya timbrados:

```php
use Facter\Sdk\Api\EmisoresApi;
use Facter\Sdk\Model\LogoUploadRequest;
use Facter\Sdk\Model\PdfFormatoRequest;

$emisores = new EmisoresApi(new \GuzzleHttp\Client(), $config);

// Logo: PNG, JPG o WebP, máximo 1.5 MB
$emisores->uploadEmisorLogo('EKU9003173C9', new LogoUploadRequest([
    'imagen_base64'  => base64_encode(file_get_contents('logo.png')),
    'nombre_archivo' => 'logo.png',
]));

// Formatos disponibles y vista previa antes de elegir
foreach ($emisores->listPdfFormatos()->getData() as $f) {
    echo $f->getClave(), ' — ', $f->getNombre(), PHP_EOL;
}
$muestra = $emisores->previewEmisorPdfFormato('EKU9003173C9', 'cfdi40_corporativo_verde');

// Elegir el formato
$emisores->setEmisorPdfFormato('EKU9003173C9', new PdfFormatoRequest([
    'formato' => 'cfdi40_corporativo_verde',
]));

// Estado actual
$pdf = $emisores->getEmisor('EKU9003173C9')->getData()->getPdf();
echo $pdf->getFormatoNombre(), ' · logo: ', $pdf->getLogo()->getTieneLogo() ? 'sí' : 'no';
```

Para quitar el logo: `$emisores->deleteEmisorLogo('EKU9003173C9')`.

---

## Acuse de cancelación

Disponible desde que se solicita la cancelación (también en proceso o rechazada):

```php
use Facter\Sdk\Api\CancelacionesApi;

$cancelaciones = new CancelacionesApi(new \GuzzleHttp\Client(), $config);

// PDF (default): representación generada por Facter.
$pdf = $cancelaciones->getCancellationAcuse($uuid);            // \SplFileObject
copy($pdf->getPathname(), "acuse-$uuid.pdf");

// XML firmado por el SAT, si existe:
if ($cancelaciones->getCancellationStatus($uuid)->getData()->getAcuseXmlDisponible()) {
    $xml = $cancelaciones->getCancellationAcuse($uuid, 'xml');
}
```

---

## Manejo de errores

Toda respuesta de error sigue el envoltorio estándar del API. Las excepciones son
`Facter\Sdk\ApiException`:

```php
try {
    $cfdis->stampCfdi($idempotencyKey, $req);
} catch (\Facter\Sdk\ApiException $e) {
    $body = json_decode($e->getResponseBody(), true);
    // $e->getCode()            → HTTP status (402, 422, 429, ...)
    // $body['code']            → código de negocio (NO_STAMPS_AVAILABLE, LOGO_INVALID, ...)
    // $body['errors']          → detalle por campo, cuando aplica
    // $body['docs']            → enlace a la doc del error
}
```

---

## Operaciones disponibles

| Recurso | Clase | Operaciones |
|---|---|---|
| CFDIs | `CFDIsApi` | Timbrar, validar, listar, consultar, XML, PDF |
| Cancelaciones | `CancelacionesApi` | Solicitar y consultar cancelación SAT, descargar acuse (PDF o XML) |
| Emisores | `EmisoresApi` | Alta, listar, detalle, subir CSD, logo y formato del PDF |
| Timbres | `TimbresApi` | Saldo del pool, reporte de consumo |

> Los webhooks **se configuran desde la aplicación web** de Facter (*Mi cuenta → Webhooks*), no por el SDK/API. Lo que el SDK te da es la **verificación de firma** de las entregas — ver [Webhooks: verifica la firma](#webhooks-verifica-la-firma).

Referencia método por método en [`docs/`](docs/) y en el portal
<https://v2.facter.com.mx/developers>.

---

## Versionado y soporte

- **SemVer.** Cada release acompaña un cambio del contrato del API; el changelog
  de releases es la referencia de cambios.
- **Soporte:** [portal de desarrolladores](https://v2.facter.com.mx/developers) ·
  issues de este repositorio.

## Licencia

[MIT](LICENSE).
