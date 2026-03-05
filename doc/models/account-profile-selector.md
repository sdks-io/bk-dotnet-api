
# Account Profile Selector

Account Profile Selector - General elements

## Structure

`AccountProfileSelector`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Acr` | `string` | Optional | Issuer's charge token. |
| `MerchantOptinId` | `string` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` |
| `Msisdn` | `string` | Optional | Consumer's mobile phone number normalized into international MSISDN format: country code + mobile phone number |
| `NetworkId` | `string` | Optional | Carrier payment method's Network ID. |
| `OptinId` | `string` | Optional | Boku-assigned unique opt-in ID. |

## Example (as XML)

```xml
<AccountProfileSelector optin-id="FAHVkwAAABNDTgAAAAAAAA" msisdn="15555551212" acr="" network-id="my-network">
  <merchant-optin-id>merchant-optin-id8</merchant-optin-id>
</AccountProfileSelector>
```

