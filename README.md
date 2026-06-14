# Dataverse OData Client

> [!WARNING]
> **This project is no longer maintained and has known vulnerable dependencies.**
>
> When I originally created this package, Microsoft's `ServiceClient` for Dataverse was fairly limited in functionality, and wrapping [Simple.OData.Client](https://github.com/simple-odata-client/Simple.OData.Client) felt like the best approach. Since then, the official `ServiceClient` has matured significantly — and Simple.OData.Client itself is no longer actively maintained.
>
> On top of that, this package currently depends on outdated and vulnerable versions of `Azure.Identity` and `Microsoft.AspNetCore`, and targets the end-of-life .NET 6 framework.
>
> For these reasons, I have decided to discontinue this project. Please consider switching to my new project: **[dataverse-serviceclient-extensions](https://github.com/LarsBauer/dataverse-serviceclient-extensions)**.

[![Build status](https://github.com/LarsBauer/DataverseODataClient/actions/workflows/dotnet.yml/badge.svg)](https://github.com/LarsBauer/DataverseODataClient/actions/workflows/dotnet.yml)
[![codecov](https://codecov.io/gh/LarsBauer/DataverseODataClient/branch/main/graph/badge.svg?token=C0Y1VMP7YA)](https://codecov.io/gh/LarsBauer/DataverseODataClient)
[![NuGet Badge](https://buildstats.info/nuget/BauerApps.DataverseODataClient)](https://www.nuget.org/packages/BauerApps.DataverseODataClient/)

This NuGet package provides a ready-to-use OData Client
for [Microsoft Dataverse Web API](https://docs.microsoft.com/en-us/powerapps/developer/data-platform/webapi/overview).

## Features

- based on the very popular and
  feature-rich [Simple.OData.Client](https://github.com/simple-odata-client/Simple.OData.Client)
- seamless integration in dependency injection and configuration concepts of .NET
- makes use of `IHttpClientFactory` to delegate `HttpClient` lifecycle to framework
- token handling based on [Azure Identity](https://docs.microsoft.com/en-us/dotnet/api/overview/azure/identity-readme),
  which offers various ways to authenticate against Dataverse
- supports e2e-traceability of requests via correlation id
- developed and targeted at Azure Functions and Azure Web Apps

## Get started

To get started with this package just install the latest version from NuGet using the dotnet CLI:

```bash
dotnet add package BauerApps.DataverseODataClient
```

After installation you can register the client in `Startup.cs`...

```csharp
using System;
using DataverseODataClient.Extensions;
using Microsoft.Extensions.DependencyInjection;

namespace DataverseODataClient.Sample
{
    public class Startup
    {
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddDataverseODataClient(options =>
            {
                options.OrganizationUrl = new Uri("https://my-organization.crm4.dynamics.com");
                options.ManagedIdentityClientId = "d0f19fa6-76ef-46cb-93ac-fcde5a4a6143"; // optional
            });
        }
    }
}
```

... and inject it for example into your `Controller`. As mentioned above this client basically is a preconfigured
version of `Simple.OData.Client`, which means you can use it the same way. If you are new to `Simple.OData.Client` head
over to the [wiki](https://github.com/simple-odata-client/Simple.OData.Client/wiki) for available features.

```csharp
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Simple.OData.Client;

namespace DataverseODataClient.Sample.Controllers
{
    [ApiController]
    [Route("[controller]")]
    public class SampleController : ControllerBase
    {
        private readonly IODataClient _client;

        public SampleController(IODataClient client)
        {
            _client = client;
        }

        [HttpGet]
        public async Task<Account> Get(string id)
        {
            return await _client
                .For<Account>()
                .Key(id)
                .FindEntryAsync();
        }
    }
}
```

## Configuration

You can configure Dataverse OData Client using `DataverseODataClientOptions`

| Option                  | Required | Description                                                                                                                                                  |
| ----------------------- | :------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| OrganizationUrl         |    ✔     | The base url of your Dataverse organization                                                                                                                   |
| ManagedIdentityClientId |          | When using a Azure user-assigned [managed identity](https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/overview) for authentication, provide the client id |

### Correlation Id

It is possible to pass a correlation id to Dataverse by registering a implementation of `ICorrelationIdProvider`. The id is then available as `tag` parameter in the shared variables. See Dataverse documentation for more information.

```csharp
// sample correlation id provider
public class HttpHeaderCorrelationIdProvider : ICorrelationIdProvider
{
    private readonly IHttpContextAccessor _httpContextAccessor;

    public HttpHeaderCorrelationIdProvider(IHttpContextAccessor httpContextAccessor)
    {
        _httpContextAccessor = httpContextAccessor;
    }

    public string GetCorrelationId()
    {
        // extract correlation id from http header
        return _httpContextAccessor.HttpContext?.Request.Headers["x-correlation-id"];
    }
}

// register in Program.cs
services.AddDataverseODataClient(options => { ... });

services.AddTransient<ICorrelationIdProvider, HttpHeaderCorrelationIdProvider>();
```
