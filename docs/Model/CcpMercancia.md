# # CcpMercancia

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bienes_transp** | **string** | Catálogo c_ClaveProdServCP. |
**descripcion** | **string** | Descripción de la mercancía. |
**cantidad** | **string** | Hasta 6 decimales. |
**clave_unidad** | **string** | Catálogo c_ClaveUnidad. |
**unidad** | **string** | Opcional. | [optional]
**material_peligroso** | **string** |  | [optional]
**cve_material_peligroso** | **string** | Número ONU (c_MaterialPeligroso). | [optional]
**embalaje** | **string** | Catálogo c_TipoEmbalaje. | [optional]
**descrip_embalaje** | **string** | Opcional. | [optional]
**peso_en_kg** | **string** | Hasta 3 decimales. |
**valor_mercancia** | **string** | Mayor a 0. | [optional]
**moneda** | **string** | Catálogo c_Moneda. | [optional]
**fraccion_arancelaria** | **string** | Solo internacional. | [optional]
**uuid_comercio_ext** | **string** | Solo internacional. | [optional]
**tipo_materia** | **string** | Solo internacional (c_TipoMateria). | [optional]
**descripcion_materia** | **string** | Obligatoria con TipoMateria 05. | [optional]
**documentacion_aduanera** | [**\Facter\Sdk\Model\CcpMercanciaDocumentacionAduaneraInner[]**](CcpMercanciaDocumentacionAduaneraInner.md) | Solo internacional. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
