
# Getting Started with Boku Direct Payments API

## Introduction

### API Security

Security is a significant consideration for payment platforms. As part of the registration process for each registered merchant account, merchants receive a security key used to authenticate communications in either direction.

Developers should consult the [Boku API Signature Authentication Guide](page:guides/api-signature-authentication-guide) for additional details with respect to implementing security on the Boku APIs.

### API Usage

When a consumer chooses to use a local payment-method (wallet), the consumer must go through an 'optin' flow to authenticate. This is accomplished using a redirect to the issuer's app or website where the consumer authenticates and completes the opt-in process.

After the consumer adds their local payment-method (wallet), as their registered payment method, the 'charge' method is used to charge the consumer's local payment-method.

If a customer decides to refund a transaction, the 'refund-charge' method can be used to refund the transaction.

### API Versioning

The Boku Payment Gateway API is versioned to provide support for changes to functionality without affecting existing integrations.  Each API URL includes version information that enables distinct functionality across different versions.

There are several types of changes that could result in a new API version:

1. New API functionality – new APIs, new parameters, additional information in responses, improved error reporting.
2. Deprecated API functionality – deprecated APIs, deprecated parameters, deprecated error messages.
3. Changes in functionality – existing functional behavior changes such as the returned result of a call. A warning is changed to an error.  Validation becomes stricter or more lenient.

In these cases, Boku will release a new API version through a new endpoint(s). When new versions of existing APIs are added, support for existing versions is maintained.  Unless otherwise stated, as a rule, compatibility is maintained across versions.  Prior supported endpoints should have unchanged behavior. If an API is deprecated and scheduled to be removed, a notice of not less than 6 months will be given.  Requests for extensions to this period can be considered.

Boku may make changes to the API within an existing version without changing the version number. An example of a non-versioning change would be the addition of an optional field to a request or to a response.

### API Calls

#### URL Scheme

All the below API calls are against URLs that follow the pattern,

`https://${api-node}.boku.com/${api-family}/${api-version}/${api-call}`

Definitions for the above placeholders:

* **api-node**: This follows the pattern '${country}-api4' (e.g. 'us-api4').
  * 'country' is the two letter country code of the end-user's payment-method against which the call is made.
  * The country code is required and is used for more efficient routing of the request.
  * The country code in the url must match the country code supplied in the `optin-request`.`country` element.
* **api-family**: Groups a family of related API methods.
  * In this API, family is either one of:
    * 'optin' - For interacting with the user or handset to obtain billing approval.
    * 'billing' - For actually performing billing operations against the user.
* **api-version**: In this version of the API, this value is always the string '3.0'.
  * Calls under different version numbers may be used in the future to introduce non-compatible API changes.
* **api-call**: The name particular API call or method to invoke, for example 'charge' or 'refund-charge'.
  * This usually matches the XML root element name, sans the '-request' suffix.

Fully qualified API call URLs are documented with each of the example calls detailed below.

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package Sdksio.ApimaticBkApi --version 1.0.1
```

You can also view the package at:
https://www.nuget.org/packages/Sdksio.ApimaticBkApi/1.0.1

## Test the SDK

The generated SDK also contain one or more Tests, which are contained in the Tests project. In order to invoke these test cases, you will need `NUnit 3.0 Test Adapter Extension` for Visual Studio. Once the SDK is complied, the test cases should appear in the Test Explorer window. Here, you can click `Run All` to execute these test cases.

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Country | `string` | Country code in ISO 3166-1-alpha-2 standard<br>*Default*: `"gb"` |
| Environment | [`Environment`](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.MerchantTestEnvironment`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |

The API client can be initialized as follows:

### Code-Based Initialization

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

### Configuration-Based Initialization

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

See the [Configuration-Based Initialization](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/configuration-based-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| MerchantTestEnvironment | **Default** |
| ProductionEnvironment | - |

## List of APIs

* [Consumer Registration](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/controllers/consumer-registration.md)
* [Account Resources](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/controllers/account-resources.md)
* [Config Resources](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/controllers/config-resources.md)
* [Charge](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/controllers/charge.md)
* [Refund](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/controllers/refund.md)
* [Forex](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/controllers/forex.md)
* [Fund-Check](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/controllers/fund-check.md)
* [Seller of Record](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/controllers/seller-of-record.md)

## SDK Infrastructure

### Configuration

* [Configuration-Based Initialization](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/configuration-based-initialization.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/http-client-configuration-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/http-callback.md)
* [HttpContext](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/http-context.md)
* [HttpRequest](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/api-exception.md)
* [ApiHelper](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/api-helper.md)
* [CustomDateTimeConverter](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/custom-date-time-converter.md)
* [UnixDateTimeConverter](https://www.github.com/sdks-io/bk-dotnet-api/tree/1.0.1/doc/unix-date-time-converter.md)

