# # CcpFigura

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tipo_figura** | **string** | Catálogo c_FiguraTransporte (01 operador, 02 propietario, 03 arrendador, 04 notificado). |
**rfc_figura** | **string** | RFC (opcional para extranjeros). | [optional]
**num_licencia** | **string** | Obligatorio para el operador. | [optional]
**nombre_figura** | **string** | Nombre o razón social. | [optional]
**num_reg_id_trib_figura** | **string** | Figura extranjera. | [optional]
**residencia_fiscal_figura** | **string** | Figura extranjera (c_Pais, distinto de MEX). | [optional]
**partes_transporte** | [**\Facter\Sdk\Model\CcpFiguraPartesTransporteInner[]**](CcpFiguraPartesTransporteInner.md) |  | [optional]
**domicilio** | [**\Facter\Sdk\Model\CcpDomicilio**](CcpDomicilio.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
