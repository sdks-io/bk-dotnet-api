# Forex

```csharp
ForexController forexController = client.ForexController;
```

## Class Name

`ForexController`


# Forex

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

The 'forex' request retrieves the latest foreign exchange rate for a given source and destination currency. Boku's foreign exchange rates are daily average mid-point rates and are updated every 24 hours.

```csharp
ForexAsync(
    Models.ForexRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ForexRequest`](../../doc/models/forex-request.md) | Body, Required | - |

## Response Type

[`Task<Models.ForexResponse>`](../../doc/models/forex-response.md)

## Example Usage

```csharp
ForexRequest body = new ForexRequest
{
    From = "EUR",
    MerchantId = "gatewaymerchant",
    To = "GBP",
};

try
{
    ForexResponse result = await forexController.ForexAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

## Example Response *(as XML)*

```xml
<forex-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
  <from>EUR</from>
  <to>GBP</to>
  <exchange-rate>0.853731</exchange-rate>
  <merchant-id>gatewaymerchant</merchant-id>
</forex-response>
```

