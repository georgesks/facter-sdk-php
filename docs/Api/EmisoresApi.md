# Facter\Sdk\EmisoresApi

All URIs are relative to https://demo.facter.com.mx/api/ext/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createEmisor()**](EmisoresApi.md#createEmisor) | **POST** /emisores | Dar de alta un emisor |
| [**deleteEmisorLogo()**](EmisoresApi.md#deleteEmisorLogo) | **DELETE** /emisores/{rfc}/logo | Quitar el logo |
| [**getEmisor()**](EmisoresApi.md#getEmisor) | **GET** /emisores/{rfc} | Detalle de emisor (incluye estatus CSD) |
| [**listEmisores()**](EmisoresApi.md#listEmisores) | **GET** /emisores | Listar emisores |
| [**listPdfFormatos()**](EmisoresApi.md#listPdfFormatos) | **GET** /pdf-formatos | Catálogo de formatos PDF |
| [**previewEmisorPdfFormato()**](EmisoresApi.md#previewEmisorPdfFormato) | **GET** /emisores/{rfc}/pdf-formato/vista-previa | Vista previa del formato PDF |
| [**setEmisorPdfFormato()**](EmisoresApi.md#setEmisorPdfFormato) | **PUT** /emisores/{rfc}/pdf-formato | Elegir el formato PDF |
| [**uploadCsd()**](EmisoresApi.md#uploadCsd) | **PUT** /emisores/{rfc}/csd | Subir/reemplazar CSD |
| [**uploadEmisorLogo()**](EmisoresApi.md#uploadEmisorLogo) | **PUT** /emisores/{rfc}/logo | Subir o reemplazar el logo |


## `createEmisor()`

```php
createEmisor($idempotency_key, $emisor_create_request): \Facter\Sdk\Model\EmisorResponse
```

Dar de alta un emisor

Da de alta un emisor a partir de su RFC. Cada cliente tiene su propia cuenta por RFC: aunque el RFC ya exista en Facter (la cuenta web de la empresa o el emisor de otro integrador), se crea una cuenta nueva de tu cliente (branch default, timbrado activo, billing PREPAGO saldo 0, sin CSD) y nunca se comparte con nadie. Si tu cliente ya tuvo ese emisor y lo desvinculó, se vuelve a vincular con su historial, su CSD y sus CFDI (responde 200 con `reused: true`). En ambos casos queda en el pool de timbres del principal. Transaccional con rollback total.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Facter\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Facter\Sdk\Api\EmisoresApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$idempotency_key = a3f1c2e4-9b8d-4c7a-8e2f-1d6b5a4c3e2f; // string | UUID único por intento de operación. Reintentar con la MISMA key devuelve el mismo resultado sin volver a ejecutar (ni cobrar) la operación.
$emisor_create_request = {"external_ref":"tenant-externo-42","razon_social":"ESCUELA KEMPER URGATE","rfc":"EKU9003173C9","regimen_fiscal":"601","codigo_postal":"64000"}; // \Facter\Sdk\Model\EmisorCreateRequest

try {
    $result = $apiInstance->createEmisor($idempotency_key, $emisor_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmisoresApi->createEmisor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotency_key** | **string**| UUID único por intento de operación. Reintentar con la MISMA key devuelve el mismo resultado sin volver a ejecutar (ni cobrar) la operación. | |
| **emisor_create_request** | [**\Facter\Sdk\Model\EmisorCreateRequest**](../Model/EmisorCreateRequest.md)|  | |

### Return type

[**\Facter\Sdk\Model\EmisorResponse**](../Model/EmisorResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteEmisorLogo()`

```php
deleteEmisorLogo($rfc): \Facter\Sdk\Model\LogoResponse
```

Quitar el logo

Quita el logo del emisor. Sus PDF vuelven a salir sin logo.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Facter\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Facter\Sdk\Api\EmisoresApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$rfc = EKU9003173C9; // string | RFC del emisor (tenant) del cliente.

try {
    $result = $apiInstance->deleteEmisorLogo($rfc);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmisoresApi->deleteEmisorLogo: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **rfc** | **string**| RFC del emisor (tenant) del cliente. | |

### Return type

[**\Facter\Sdk\Model\LogoResponse**](../Model/LogoResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getEmisor()`

```php
getEmisor($rfc): \Facter\Sdk\Model\EmisorResponse
```

Detalle de emisor (incluye estatus CSD)

Detalle del emisor, incluyendo el estatus y vigencia de su CSD y el bloque `pdf` (formato y logo de sus PDF).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Facter\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Facter\Sdk\Api\EmisoresApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$rfc = EKU9003173C9; // string | RFC del emisor (tenant) del cliente.

try {
    $result = $apiInstance->getEmisor($rfc);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmisoresApi->getEmisor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **rfc** | **string**| RFC del emisor (tenant) del cliente. | |

### Return type

[**\Facter\Sdk\Model\EmisorResponse**](../Model/EmisorResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listEmisores()`

```php
listEmisores(): \Facter\Sdk\Model\ListEmisores200Response
```

Listar emisores

Lista los emisores (tenants) vinculados al cliente del API key. Incluye a tu propia cuenta principal (registrada automáticamente como emisor de su RFC), identificable por `is_principal: true`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Facter\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Facter\Sdk\Api\EmisoresApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listEmisores();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmisoresApi->listEmisores: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Facter\Sdk\Model\ListEmisores200Response**](../Model/ListEmisores200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listPdfFormatos()`

```php
listPdfFormatos(): \Facter\Sdk\Model\ListPdfFormatos200Response
```

Catálogo de formatos PDF

Formatos de PDF que puede usar un emisor: los mismos que se eligen en la aplicación web (Configuración → Formato del CFDI). Usa la `clave` en `PUT /emisores/{rfc}/pdf-formato`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Facter\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Facter\Sdk\Api\EmisoresApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listPdfFormatos();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmisoresApi->listPdfFormatos: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Facter\Sdk\Model\ListPdfFormatos200Response**](../Model/ListPdfFormatos200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `previewEmisorPdfFormato()`

```php
previewEmisorPdfFormato($rfc, $formato): \SplFileObject
```

Vista previa del formato PDF

PDF de muestra con datos de ejemplo, el formato indicado (o el vigente si no envías `formato`) y el logo actual del emisor. Sirve para revisar cómo se verá antes de elegirlo. No consume timbres ni guarda nada.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Facter\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Facter\Sdk\Api\EmisoresApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$rfc = EKU9003173C9; // string | RFC del emisor (tenant) del cliente.
$formato = cfdi40_grafito; // string | Clave de `GET /pdf-formatos`. Si no se envía, usa el formato vigente del emisor.

try {
    $result = $apiInstance->previewEmisorPdfFormato($rfc, $formato);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmisoresApi->previewEmisorPdfFormato: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **rfc** | **string**| RFC del emisor (tenant) del cliente. | |
| **formato** | **string**| Clave de &#x60;GET /pdf-formatos&#x60;. Si no se envía, usa el formato vigente del emisor. | [optional] |

### Return type

**\SplFileObject**

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/pdf`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setEmisorPdfFormato()`

```php
setEmisorPdfFormato($rfc, $pdf_formato_request): \Facter\Sdk\Model\PdfFormatoResponse
```

Elegir el formato PDF

Elige el formato del PDF del emisor. Aplica a todos sus PDF, también a los de CFDI ya timbrados (el PDF se genera al vuelo desde el XML) y a los que genere desde la aplicación web. Sin configurar, el emisor usa `cfdi40_default` (Clásico).  No cambia el XML ni el timbrado: solo la representación impresa.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Facter\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Facter\Sdk\Api\EmisoresApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$rfc = EKU9003173C9; // string | RFC del emisor (tenant) del cliente.
$pdf_formato_request = {"formato":"cfdi40_corporativo_verde"}; // \Facter\Sdk\Model\PdfFormatoRequest

try {
    $result = $apiInstance->setEmisorPdfFormato($rfc, $pdf_formato_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmisoresApi->setEmisorPdfFormato: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **rfc** | **string**| RFC del emisor (tenant) del cliente. | |
| **pdf_formato_request** | [**\Facter\Sdk\Model\PdfFormatoRequest**](../Model/PdfFormatoRequest.md)|  | |

### Return type

[**\Facter\Sdk\Model\PdfFormatoResponse**](../Model/PdfFormatoResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `uploadCsd()`

```php
uploadCsd($rfc, $csd_upload_request): \Facter\Sdk\Model\CsdUploadResponse
```

Subir/reemplazar CSD

Carga el CSD del emisor. Validaciones sin excepción: que sea CSD y no FIEL (Key Usage), vigencia, correspondencia cert/key, RFC del certificado = RFC del emisor. Reemplazo atómico (valida antes de tocar el CSD vigente).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Facter\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Facter\Sdk\Api\EmisoresApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$rfc = EKU9003173C9; // string | RFC del emisor (tenant) del cliente.
$csd_upload_request = {"cer_base64":"MIIF...","key_base64":"MIIE...","password":"••••••••"}; // \Facter\Sdk\Model\CsdUploadRequest

try {
    $result = $apiInstance->uploadCsd($rfc, $csd_upload_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmisoresApi->uploadCsd: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **rfc** | **string**| RFC del emisor (tenant) del cliente. | |
| **csd_upload_request** | [**\Facter\Sdk\Model\CsdUploadRequest**](../Model/CsdUploadRequest.md)|  | |

### Return type

[**\Facter\Sdk\Model\CsdUploadResponse**](../Model/CsdUploadResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `uploadEmisorLogo()`

```php
uploadEmisorLogo($rfc, $logo_upload_request): \Facter\Sdk\Model\LogoResponse
```

Subir o reemplazar el logo

Sube o reemplaza el logo del emisor. Aparece en el PDF de sus CFDI (`GET /cfdis/{uuid}/pdf`) y en cualquier PDF que el emisor genere desde la aplicación web: es el mismo logo de *Mi Empresa*.  - Imagen **PNG, JPG o WebP** en base64 (se acepta data URI `data:image/png;base64,...`). El tipo se detecta del contenido. - Máximo **1.5 MB** y **5000 px** por lado. Recomendado: PNG con fondo transparente, de unos 600 × 200 px. - Reemplaza el logo anterior. Repetir la llamada deja el mismo resultado, así que no requiere `Idempotency-Key`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Facter\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Facter\Sdk\Api\EmisoresApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$rfc = EKU9003173C9; // string | RFC del emisor (tenant) del cliente.
$logo_upload_request = {"imagen_base64":"iVBORw0KGgoAAAANSUhEUgAA...","nombre_archivo":"logo-escuela.png"}; // \Facter\Sdk\Model\LogoUploadRequest

try {
    $result = $apiInstance->uploadEmisorLogo($rfc, $logo_upload_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmisoresApi->uploadEmisorLogo: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **rfc** | **string**| RFC del emisor (tenant) del cliente. | |
| **logo_upload_request** | [**\Facter\Sdk\Model\LogoUploadRequest**](../Model/LogoUploadRequest.md)|  | |

### Return type

[**\Facter\Sdk\Model\LogoResponse**](../Model/LogoResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
