# # CartaPorte31

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **string** | Opcional: Facter pone 3.1. | [optional]
**id_ccp** | **string** | Opcional y recomendado omitirlo: Facter lo genera (único por carta porte). | [optional]
**transp_internac** | **string** |  | [optional]
**entrada_salida_merc** | **string** | Solo internacional. | [optional]
**pais_origen_destino** | **string** | Solo internacional. Catálogo c_Pais. | [optional]
**via_entrada_salida** | **string** | Solo internacional. Catálogo c_CveTransporte (01 &#x3D; autotransporte). | [optional]
**total_dist_rec** | **string** | Opcional: Facter lo calcula. Si lo mandas debe ser la suma de DistanciaRecorrida de los destinos. | [optional]
**regimenes_aduaneros** | [**\Facter\Sdk\Model\CartaPorte31RegimenesAduanerosInner[]**](CartaPorte31RegimenesAduanerosInner.md) | Solo internacional. | [optional]
**ubicaciones** | [**\Facter\Sdk\Model\CcpUbicacion[]**](CcpUbicacion.md) |  |
**mercancias** | [**\Facter\Sdk\Model\CcpMercancias**](CcpMercancias.md) |  |
**figura_transporte** | [**\Facter\Sdk\Model\CcpFigura[]**](CcpFigura.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
