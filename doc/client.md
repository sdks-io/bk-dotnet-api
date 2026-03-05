
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Country | `string` | Country code in ISO 3166-1-alpha-2 standard<br>*Default*: `"gb"` |
| Environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.MerchantTestEnvironment`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |

The API client can be initialized as follows:

## Code-Based Initialization

```csharp
using BokuDirectPaymentsAPI.Standard;

namespace ConsoleApp;

BokuDirectPaymentsAPIClient client = new BokuDirectPaymentsAPIClient.Builder()
    .HttpClientConfig(httpClientConfig =>
        httpClientConfig.Timeout(TimeSpan.FromSeconds(100)))
    .Environment(BokuDirectPaymentsAPI.Standard.Environment.MerchantTestEnvironment)
    .Country("gb")
    .Build();
```

## Configuration-Based Initialization

```csharp
using BokuDirectPaymentsAPI.Standard;
using Microsoft.Extensions.Configuration;

namespace ConsoleApp;

// Build the IConfiguration using .NET conventions (JSON, environment, etc.)
var configuration = new ConfigurationBuilder()
    .AddJsonFile("config.json")
    .AddEnvironmentVariables() // [optional] read environment variables
    .Build();

// Instantiate your SDK and configure it from IConfiguration
var client = BokuDirectPaymentsAPIClient
    .FromConfiguration(configuration.GetSection("BokuDirectPaymentsAPI"));
```

See the [Configuration-Based Initialization](../doc/configuration-based-initialization.md) section for details.

## Boku Direct Payments APIClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description |
|  --- | --- |
| ConsumerRegistrationController | Gets ConsumerRegistrationController controller. |
| ChargeController | Gets ChargeController controller. |
| RefundController | Gets RefundController controller. |
| AccountResourcesController | Gets AccountResourcesController controller. |
| ForexController | Gets ForexController controller. |
| FundCheckController | Gets FundCheckController controller. |
| ConfigResourcesController | Gets ConfigResourcesController controller. |
| SellerOfRecordController | Gets SellerOfRecordController controller. |

### Properties

| Name | Description | Type |
|  --- | --- | --- |
| HttpClientConfiguration | Gets the configuration of the Http Client associated with this client. | [`IHttpClientConfiguration`](../doc/http-client-configuration.md) |
| Timeout | Http client timeout. | `TimeSpan` |
| Environment | Current API environment. | `Environment` |
| Country | Country code in ISO 3166-1-alpha-2 standard | `string` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `GetBaseUri(Server alias = Server.Default)` | Gets the URL for a particular alias in the current environment and appends it with template parameters. | `string` |
| `ToBuilder()` | Creates an object of the Boku Direct Payments APIClient using the values provided for the builder. | `Builder` |

## Boku Direct Payments APIClient Builder Class

Class to build instances of Boku Direct Payments APIClient.

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `HttpClientConfiguration(Action<`[`HttpClientConfiguration.Builder`](../doc/http-client-configuration-builder.md)`> action)` | Gets the configuration of the Http Client associated with this client. | `Builder` |
| `Timeout(TimeSpan timeout)` | Http client timeout. | `Builder` |
| `Environment(Environment environment)` | Current API environment. | `Builder` |
| `Country(string country)` | Country code in ISO 3166-1-alpha-2 standard | `Builder` |

