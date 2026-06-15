# Installation

Pool is distributed as the `MSL.Pool` NuGet package. This page gets it into your project; the [Quickstart](Quickstart) leases your first item.

## Add the package

From your project directory, run:

```bash
dotnet add package MSL.Pool
```

Or add the reference to your `.csproj` directly:

```xml
<PackageReference Include="MSL.Pool" />
```

## Target framework

Pool targets .NET 10. Set your project's framework to `net10.0` or later:

```xml
<TargetFramework>net10.0</TargetFramework>
```

## Confirm the reference

The public types live in the `Pool` namespace. Add the using and the compiler resolves `IPool<TPoolItem>`:

```csharp
using Pool;
```

If that compiles, the package is wired in. Continue to the [Quickstart](Quickstart) to register a pool and lease an item.
