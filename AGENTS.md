# NHibernate.Extensions.Logging Developer Guidelines

Use Microsoft.Extensions.Logging as an NHibernate logging provider.

## Commands
- Build: `dotnet build -c Release`
- Test: `dotnet test --coverage --coverage-output-format cobertura`
- Check for vulnerable packages: `dotnet list <project> package --vulnerable --include-transitive`

## Pointers
- Package management: `Directory.Packages.props`
- Core library implementation: `src/NHibernate.Extensions.Logging/MicrosoftLogger.cs`
- Test suite: `test/NHibernate.Extensions.Logging.Tests/MicrosoftLoggerTests.cs`
- Sample usage: `samples/SampleApp/Program.cs`

## Dependency Versioning & TargetFramework Policy
- **Minimum-compatible floor**: `src/` pins `NHibernate` via `VersionOverride` to declare the minimum supported version for consumers. Tests reference `src` without override, exercising this floor in CI.
- **Latest version ceiling**: Samples reference `FluentNHibernate`, pulling the latest central `NHibernate` via `CentralPackageTransitivePinningEnabled`.
- **Raising the floor**: Only bump the floor for concrete CVEs or required APIs (verify via `dotnet list <project> package --vulnerable`).
- **Framework references**: In `Directory.Packages.props`, `Microsoft.Extensions.Logging.Abstractions` is pinned only for `netstandard2.0`; `net8.0` uses `FrameworkReference Include="Microsoft.AspNetCore.App"`.
- **TFMs**: `src` targets LTS `netstandard2.0;net8.0` without `#if` branching; `test` and `samples` track the latest .NET SDK to catch forward-compatibility issues early.
