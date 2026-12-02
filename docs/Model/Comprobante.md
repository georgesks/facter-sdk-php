# # Comprobante

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **string** |  |
**serie** | **string** |  | [optional]
**folio** | **string** |  | [optional]
**forma_pago** | **string** | Catálogo c_FormaPago. Omitir en comprobantes tipo P y T. En una NC con TipoRelacion 07 (aplicación de anticipo) debe ser 30. | [optional]
**metodo_pago** | **string** | Omitir en comprobantes tipo P y T. | [optional]
**condiciones_de_pago** | **string** | Omitir en comprobantes tipo P y T. | [optional]
**sub_total** | **string** | En comprobantes tipo P y T debe ser 0. |
**descuento** | **string** | Omitir en comprobantes tipo P y T. | [optional]
**moneda** | **string** | Catálogo c_Moneda. XXX para comprobantes tipo P; en tipo T se recomienda XXX (otra moneda solo genera un aviso). |
**tipo_cambio** | **string** | Requerido cuando Moneda ≠ MXN/XXX. Con Moneda XXX no debe enviarse. | [optional]
**total** | **string** | En comprobantes tipo P y T debe ser 0. |
**tipo_de_comprobante** | **string** | I&#x3D;Ingreso, E&#x3D;Egreso/NC, P&#x3D;Pago, T&#x3D;Traslado. |
**exportacion** | **string** |  |
**lugar_expedicion** | **string** | Código postal del emisor. |
**emisor** | [**\Facter\Sdk\Model\CfdiEmisor**](CfdiEmisor.md) |  |
**receptor** | [**\Facter\Sdk\Model\CfdiReceptor**](CfdiReceptor.md) |  |
**conceptos** | [**\Facter\Sdk\Model\Concepto[]**](Concepto.md) |  |
**impuestos** | [**\Facter\Sdk\Model\ImpuestosComprobante**](ImpuestosComprobante.md) |  | [optional]
**cfdi_relacionados** | [**\Facter\Sdk\Model\CfdiRelacionadoGrupo[]**](CfdiRelacionadoGrupo.md) | Array de grupos de CFDIs relacionados (uno por TipoRelacion). Requerido en tipo E (Nota de Crédito); opcional en I y T (p. ej. 04 sustitución, 05 traslado de mercancías facturadas, 07 anticipo); null/omitido si no aplica. Cada UUID se busca entre los CFDI que el emisor timbró en Facter: si no está, solo genera el aviso RELATED-UUID-NOT-FOUND (pudo timbrarse en otro sistema). | [optional]
**complemento** | [**\Facter\Sdk\Model\Complemento**](Complemento.md) | Complemento.Pagos requerido en tipo P; Complemento.CartaPorte para fletes con Carta Porte 3.1; null/omitido si no aplica. | [optional]
**informacion_global** | [**\Facter\Sdk\Model\InformacionGlobal**](InformacionGlobal.md) | Factura global (público en general); null/omitido si no aplica. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
