# Facter\Sdk\CancelacionesApi

All URIs are relative to https://demo.facter.com.mx/api/ext/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getCancellationAcuse()**](CancelacionesApi.md#getCancellationAcuse) | **GET** /cfdis/{uuid}/cancelacion/acuse | Descargar acuse de cancelación |
| [**getCancellationStatus()**](CancelacionesApi.md#getCancellationStatus) | **GET** /cfdis/{uuid}/cancelacion | Estatus de cancelación |
| [**requestCancellation()**](CancelacionesApi.md#requestCancellation) | **POST** /cfdis/{uuid}/cancelacion | Solicitar cancelación SAT |


## `getCancellationAcuse()`

```php
getCancellationAcuse($uuid, $formato): \SplFileObject
```

Descargar acuse de cancelación

Acuse de la cancelación del CFDI, para respaldarla ante el receptor. Disponible desde que se solicita la cancelación (también en proceso o rechazada).  - `formato=pdf` (default): acuse generado al vuelo por Facter con los datos del comprobante, el motivo, el folio de sustitución, la fecha y el código de respuesta del SAT, el estatus actual con la última consulta y el sello del SAT. Es una representación: el comprobante con validez es el XML firmado. - `formato=xml`: acuse firmado por el SAT, tal como lo regresó el PAC al solicitar la cancelación. `GET /cfdis/{uuid}/cancelacion` indica en `acuse_xml_disponible` si existe.  El acuse que publica el portal del SAT no se ofrece por API: se obtiene con la e.firma del emisor.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Facter\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Facter\Sdk\Api\CancelacionesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$uuid = AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE; // string | UUID (Folio Fiscal) del CFDI.
$formato = 'pdf'; // string | pdf (default) o xml.

try {
    $result = $apiInstance->getCancellationAcuse($uuid, $formato);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CancelacionesApi->getCancellationAcuse: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **uuid** | **string**| UUID (Folio Fiscal) del CFDI. | |
| **formato** | **string**| pdf (default) o xml. | [optional] [default to &#39;pdf&#39;] |

### Return type

**\SplFileObject**

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/pdf`, `application/xml`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCancellationStatus()`

```php
getCancellationStatus($uuid): \Facter\Sdk\Model\CancellationStatusResponse
```

Estatus de cancelación

Devuelve el estado actual del flujo de cancelación SAT del CFDI.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Facter\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Facter\Sdk\Api\CancelacionesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$uuid = AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE; // string | UUID (Folio Fiscal) del CFDI.

try {
    $result = $apiInstance->getCancellationStatus($uuid);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CancelacionesApi->getCancellationStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **uuid** | **string**| UUID (Folio Fiscal) del CFDI. | |

### Return type

[**\Facter\Sdk\Model\CancellationStatusResponse**](../Model/CancellationStatusResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `requestCancellation()`

```php
requestCancellation($uuid, $idempotency_key, $cancellation_request): \Facter\Sdk\Model\CancellationStatusResponse
```

Solicitar cancelación SAT

Solicita la cancelación ante el SAT. Respuesta `202 Accepted`: el proceso es asíncrono (puede tardar hasta 72 h hábiles con aceptación del receptor). Seguir por GET o webhook `cfdi.cancelado`.  **Motivo 01 (con sustitución).** El SAT solo acepta el motivo 01 si el CFDI de `folio_sustitucion_uuid` declara `CfdiRelacionados` tipo 04 hacia el que se cancela; si no, recibe la solicitud y luego la descarta (`cfdi.cancelacion_rechazada`). Antes de enviar, Facter revisa el folio con sus propios datos: - Mismo UUID que el que se cancela → `422 FOLIO_SUSTITUCION_MISMO_UUID`. - CFDI del emisor cancelado o sin timbrar → `422 FOLIO_SUSTITUCION_NO_VIGENTE`. - CFDI del emisor sin relación 04 registrada en Facter → se envía y el `202` trae `data.warnings[].code = FOLIO_SUSTITUCION_SIN_RELACION_04`. - UUID que no está entre los CFDIs del emisor (p. ej. timbrado con otro PAC) → se envía y el `202` trae `data.warnings[].code = FOLIO_SUSTITUCION_NO_VERIFICADO`.  Una advertencia no impide la cancelación: indica que el SAT probablemente la rechazará.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Facter\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Facter\Sdk\Api\CancelacionesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$uuid = AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE; // string | UUID (Folio Fiscal) del CFDI.
$idempotency_key = a3f1c2e4-9b8d-4c7a-8e2f-1d6b5a4c3e2f; // string | UUID único por intento de operación. Reintentar con la MISMA key devuelve el mismo resultado sin volver a ejecutar (ni cobrar) la operación.
$cancellation_request = {"motivo":"02"}; // \Facter\Sdk\Model\CancellationRequest

try {
    $result = $apiInstance->requestCancellation($uuid, $idempotency_key, $cancellation_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CancelacionesApi->requestCancellation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **uuid** | **string**| UUID (Folio Fiscal) del CFDI. | |
| **idempotency_key** | **string**| UUID único por intento de operación. Reintentar con la MISMA key devuelve el mismo resultado sin volver a ejecutar (ni cobrar) la operación. | |
| **cancellation_request** | [**\Facter\Sdk\Model\CancellationRequest**](../Model/CancellationRequest.md)|  | |

### Return type

[**\Facter\Sdk\Model\CancellationStatusResponse**](../Model/CancellationStatusResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
