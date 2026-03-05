
# Result

The 'result' element is defined in every response type. It is used to convey the outcome of an API request.

## Structure

`Result`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Message` | `string` | Required | Description of the reason code |
| `ReasonCode` | `int` | Required | Provides additional information for the status |
| `Retriable` | `bool` | Required | **true** if the request can be retried; **false** otherwise |
| `Status` | [`ResultStatusEnum`](../../doc/models/result-status-enum.md) | Required | The status of the operation |
| `InvalidRequestFields` | [`List<InvalidRequestField>`](../../doc/models/invalid-request-field.md) | Optional | - |
| `RetryDelay` | `int?` | Optional | Minimum milliseconds to delay before re-trying request |

## Example (as XML)

```xml
<result status="OK">
  <reason-code>0</reason-code>
  <message>Operation Successful</message>
  <retriable>false</retriable>
  <invalid-request-fields>
    <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
  </invalid-request-fields>
  <retry-delay>144</retry-delay>
</result>
```

