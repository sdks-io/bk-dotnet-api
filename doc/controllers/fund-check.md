# Fund-Check

```csharp
FundCheckController fundCheckController = client.FundCheckController;
```

## Class Name

`FundCheckController`


# Schedule Fund Check

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

The 'fund-check' request schedules a balance check for a given optin for the amount send in request. If there is not enough balance, sms is send for further user action to top-up balance. Sms will only be send once every seven days for any number of fund-check request.

```csharp
ScheduleFundCheckAsync(
    Models.FundCheckRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`FundCheckRequest`](../../doc/models/fund-check-request.md) | Body, Required | - |

## Response Type

[`Task<Models.FundCheckResponse>`](../../doc/models/fund-check-response.md)

## Example Usage

```csharp
FundCheckRequest body = new FundCheckRequest
{
    Amount = 12.34,
    Currency = "GBP",
    MerchantId = "payment-gatewaytest",
    OptinId = "IVXecDoa2f6Y3oOqp1f7",
};

try
{
    FundCheckResponse result = await fundCheckController.ScheduleFundCheckAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

## Example Response *(as XML)*

```xml
<fund-check-response>
  <merchant-id>payment-gateway-test</merchant-id>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
</fund-check-response>
```

