# Blazor

A Blazor WebAssembly app with account registration and sign-in, on .NET 8.

| Project | What it is |
| --- | --- |
| `Client` | The Blazor WebAssembly app, with MudBlazor components |
| `Api` | The ASP.NET Core API: accounts and login, with JWT sign-in and Swagger |
| `Business` | The registration and login services |
| `Data` | EF Core and ASP.NET Core Identity on SQL Server, with the migrations |
| `Shared` | Models and FluentValidation validators the client and API both use |

## Running it

The API needs a SQL Server connection string named `DefaultConnection`, and `JwtIssuer`, `JwtAudience` and
`JwtSecurityKey` settings. Then, from the repo's root:

```bash
dotnet ef database update --project Data
dotnet run --project Api --launch-profile https
dotnet run --project Client --launch-profile https
```

The API runs on https://localhost:7109 (Swagger at `/swagger`) and the client on https://localhost:7141.
