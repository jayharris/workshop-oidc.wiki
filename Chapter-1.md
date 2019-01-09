# Chapter 1: The Identity Provider

## 1.0: Install IdentityServer NuGet Packages

```bash
# From ./src/IdentityProvider
dotnet add package IdentityServer4.AspNetIdentity
```

## 1.1: Register IdentityServer with the Application
`IdentityProvider\Startup.cs`
```csharp
using IdentityServer4.Models;
```

`IdentityProvider\Startup.cs` at the end of `ConfigureServices`
```csharp
var identityServerBuilder = services.AddIdentityServer()
  .AddInMemoryIdentityResources(Enumerable.Empty<IdentityResource>())
  .AddInMemoryApiResources(Enumerable.Empty<ApiResource>())
  .AddInMemoryClients(Enumerable.Empty<Client>())
  .AddAspNetIdentity<IdentityUser>();
```

`IdentityProvider\Startup.cs` within 'Configure', replace `app.UseAuthentication();`
```csharp
//app.UseAuthentication();
app.UseIdentityServer();
```