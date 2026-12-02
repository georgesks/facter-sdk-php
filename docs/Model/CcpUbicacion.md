# # CcpUbicacion

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tipo_ubicacion** | **string** |  |
**id_ubicacion** | **string** | Opcional: Facter asigna OR000001/DE000001 consecutivos. | [optional]
**rfc_remitente_destinatario** | **string** | RFC de quien entrega (Origen) o recibe (Destino). Extranjero: XEXX010101000. |
**nombre_remitente_destinatario** | **string** | Nombre o razón social. | [optional]
**num_reg_id_trib** | **string** | Obligatorio con RFC XEXX010101000. | [optional]
**residencia_fiscal** | **string** | Obligatorio con RFC XEXX010101000 (c_Pais, distinto de MEX). | [optional]
**fecha_hora_salida_llegada** | **string** | Hora local sin zona horaria (AAAA-MM-DDTHH:MM:SS). |
**distancia_recorrida** | **string** | Obligatorio en destinos (km). | [optional]
**domicilio** | [**\Facter\Sdk\Model\CcpDomicilio**](CcpDomicilio.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
