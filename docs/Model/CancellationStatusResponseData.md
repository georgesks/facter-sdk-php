# # CancellationStatusResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **string** |  | [optional]
**cancel_status** | **string** | Estado del flujo de cancelación SAT. | [optional]
**acuse_xml_disponible** | **bool** | Solo en la consulta (GET): si Facter tiene el acuse firmado por el SAT (&#x60;GET /cfdis/{uuid}/cancelacion/acuse?formato&#x3D;xml&#x60;). El PDF siempre está disponible. | [optional]
**warnings** | [**\Facter\Sdk\Model\CancellationStatusResponseDataWarningsInner[]**](CancellationStatusResponseDataWarningsInner.md) | Solo en la solicitud (POST) con motivo 01: advertencias sobre el folio de sustitución. La solicitud sí se envió al SAT. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
