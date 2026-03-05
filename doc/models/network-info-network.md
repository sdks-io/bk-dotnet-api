
# Network Info Network

## Structure

`NetworkInfoNetwork`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Country` | `string` | Required | - |
| `Id` | `string` | Required | - |
| `Name` | `string` | Required | - |
| `Logo` | `string` | Optional | - |
| `MccMncMappings` | [`List<MccMncMapping>`](../../doc/models/mcc-mnc-mapping.md) | Optional | - |
| `PaymentMethod` | `string` | Optional | - |
| `Status` | [`StatusEnum?`](../../doc/models/status-enum.md) | Optional | - |

## Example (as XML)

```xml
<NetworkInfoNetwork country="country4" id="id0" name="name0" logo="logo4" payment-method="payment-method2" status="pending">
  <mcc-mnc-mappings>
    <mcc-mnc-mappings mcc="mcc8" mnc="mnc0"></mcc-mnc-mappings>
  </mcc-mnc-mappings>
</NetworkInfoNetwork>
```

