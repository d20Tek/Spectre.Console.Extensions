# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Upcoming Release v1.57.4 (not yet published)

### Changed
- Updated centrally managed Microsoft ASP.NET Core and Extensions packages from 10.0.14 to 10.0.16.

### Security
- Updated `Microsoft.Extensions.Configuration.Json` to 10.0.16, resolving vulnerable `System.Text.Json` 10.0.14 to 10.0.16 on `net9.0`. NuGet reported no vulnerable packages across all projects after restore. `Microsoft.Extensions.Validation` was not present in any resolved project graph.

## Release v1.57.3 (Current)
### Added
- `PathPrompt`: a filesystem path prompt with existence validation and Tab auto-completion. New public API includes `PathPrompt` (`WithBaseDirectory`, `WithPathKind`, `WithExtensions`, `WithDefaultValue`, `WithErrorMessage`, `WithPromptStyle`, `MustExist`, `IncludeHidden`, `Show`, `ShowAsync`) and the `PathKind` enum (`Any`, `File`, `Directory`). The prompt reuses the existing `HistoryTextPrompt<T>` low-level input and auto-complete infrastructure.

### Changed
- Updated package references to latest versions.
- Updated `Spectre.Console.Cli` package references to version 0.57.2.

### Fixed
- `PathPrompt`: Backspace now correctly erases the previous character on screen instead of only removing it from the internal buffer.
- `PathPrompt`: Tab auto-completion is now path-aware. It resolves and completes against the directory implied by the currently typed path (relative or absolute, for example `c:\dev`), instead of always completing against the base directory's entries.
- `PathPrompt`: Repeated Tab presses now cycle through sibling entries of the resolved directory instead of unexpectedly descending into the first matched subdirectory.
- `PathPrompt`: RightArrow and DownArrow, when the cursor is at the end of a directory suggestion, now descend into that directory so subsequent Tab presses cycle its contents.
- `PathPrompt`: Completed rooted directory paths (for example `c:\`) no longer get a duplicated path separator appended.

### Breaking Changes
- `Spectre.Console.Cli` 0.57.2 changed the base `Command.Execute`, `Command<TSettings>.Execute`, and `AsyncCommand.ExecuteAsync` members from `protected` to `public`. All command overrides in this repository (and in consuming projects) must change their `Execute`/`ExecuteAsync` overrides from `protected override` to `public override`, or they will fail to compile.

## Release v1.57.2
### Added
- Fluent test assertions over command app results in the `Testing` namespace. New public API includes `CommandAppResultAssertionExtensions` (`Should`, `ShouldSucceed`, `ShouldFail`, `ShouldReturnExitCode`), the chainable `CommandAppResultAssertions` type (with `And*` methods for exit code and output checks such as `AndOutputContains`, `AndOutputDoesNotContain`, `AndOutputMatches`, `AndOutputIsEmpty`, and `AndOutputIsNotEmpty`), and the framework-agnostic `CommandAppAssertionException`.

### Changed
- Updated package references to latest versions.
- Updated nuget-release script to use Nuget Trusted Publishing. 

## Release v1.57.1
### Added
- Public `CommandAppBuilder.Registrar` getter and `CommandAppBuilder.GetServiceCollection()` helper so add-on extension packages can access the builder's DI container.
- Verbosity-aware logging that renders through Spectre.Console. New public API includes `LoggingCommandAppBuilderExtensions.WithLogging`, `SpectreLoggingExtensions.AddSpectreConsole`, `SpectreConsoleLoggerProvider`, `SpectreConsoleLogger`, `SpectreConsoleLoggerOptions`, and the `VerbosityLevel`/`LogLevel` mapping extensions.
- New `Logging.Cli` sample that demonstrates enabling verbosity-aware logging with `WithLogging` and injecting `ILogger<T>` into a command.
- New `D20Tek.Spectre.Console.Extensions.Configuration` package that adds Microsoft.Extensions.Configuration and Options binding to the builder. New public API includes `ConfigurationCommandAppBuilderExtensions.WithConfiguration` and `ConfigurationCommandAppBuilderExtensions.WithOptions<TOptions>`.
- New `Configuration.Cli` sample that demonstrates binding configuration with `WithConfiguration` and injecting `IOptions<T>` bound via `WithOptions<TOptions>` into a command.
- New `D20Tek.Spectre.Console.Extensions.Hosting` package that bridges Spectre.Console.Cli to the .NET Generic Host (`Microsoft.Extensions.Hosting`). New public API includes `HostCommandAppExtensions.RunCommandAppAsync`, `HostCommandAppExtensions.RunCommandApp`, `HostCommandAppExtensions.CreateCommandApp`, `HostCommandAppExtensions.CreateCommandAppBuilder`, and the `HostCommandAppBuilder` fluent builder. Run-time registrations captured from Spectre resolve through a composite provider, so a Spectre-registered type can depend on another Spectre-registered type while host services still take precedence.
- New `HostStartupBase` and `HostStartupExtensions.WithStartup<TStartup>` in the Hosting package, providing a host-aware startup that splits `ConfigureServices` (run pre-build against the host's `IServiceCollection`) from `ConfigureCommands` (applied post-build when the CommandApp is built).
- New `GenericHost.Cli` sample that demonstrates bridging Spectre.Console.Cli to the .NET Generic Host so command types resolve from the host's service provider.
- New `docs/` documentation site with a flat structure: an introduction, a detailed getting-started guide, targeted `guide-*.md` task guides, and an `api-reference.md` hub with per-topic and per-package `api-reference-*.md` references covering the core, Configuration, Hosting, and MoreContainers packages.
- New `StoreFront-E2E` flagship sample: an interactive store front CLI backed by Entity Framework Core and SQLite that combines the `CommandAppBuilder` pipeline, dependency injection, configuration and options binding, verbosity-aware logging, the currency and table controls, and an interactive shell default command, along with a companion test project demonstrating the unit, command, and end-to-end testing helpers.

### Changed
- Upgraded Spectre dependencies to latest version 0.57.2.
- Updated other dependencies to latest versions.
- `LoggingCommandAppBuilderExtensions.WithLogging` now uses the new `GetServiceCollection()` accessor instead of reaching through the internal registrar.
- `SpectreLoggingExtensions.AddSpectreConsole` now sets the logging builder's minimum level from the mapped verbosity, so Debug and Trace entries are emitted when a more detailed verbosity is requested.
- The Configuration and MoreContainers packages now ship dedicated, package-specific README files (packed as the NuGet package readme) instead of the root repository README.
- Enabled SourceLink, symbol packages (snupkg), deterministic builds, and a shared package icon across all four NuGet packages, and consolidated shared package metadata and version into `Directory.Build.props`.

### Fixed
- Corrected XML documentation on `LamarTypeResolver`, which previously referred to SimpleInjector instead of Lamar.
- Enabled XML documentation generation for the MoreContainers package and documented the previously undocumented public members so all four packages ship complete API docs.

## Release v1.56.1
* Upgraded Spectre dependencies to latest version 0.56.
* Updated other dependencies to latest versions.

## Release v1.55.1
* Upgraded Spectre dependencies to latest version 0.55.2.
* Handled breaking changes to Command/AsyncCommand Execute methods moving to protected.
* **NOTE:** This is a breaking change for anyone who has derived from Command or AsyncCommand classes. You will need to change your Execute method to be protected override instead of public override in your CLI projects.
* Updated other dependencies to latest versions.

## Release v1.54.1
* Upgraded Spectre dependencies to latest version 0.54.
* Updated library projects to support both .NET 9 & 10.
* Upgraded unit test and sample projects to .NET 10.
* Updated build scripts to required .NET 10.

## Release v1.53.1
* Upgraded Spectre dependencies to latest version 0.53.
* Handled breaking changes to Command/AsyncCommand Execute methods.
* Added AnsiConsoleExtensions.WriteMessages & WriteMessagesConditional to write multi-line markup text.

## Release v1.52.1
* Upgraded Spectre dependencies to latest version 0.52.
* Modernized code in Spectre.Console.Extensions, unit tests, and sample projects.
* Upgraded to MsTest 4.0, which required updates to some tests and how Assert is called.

## Release v1.50.1.7
* Implemented CurrencyPrompt control, a TextPrompt (culture-aware) for currency input validation and conversion to decimal value.
* Implemented CurrencyPresenter control to show currency in a culture-aware way, including abbreviations for large values.
* Ensured CurrencyPresenter abbreviations worked in various locale configurations.
* Added unit tests.

## Release v1.50.1.6
* Updated dependent packages to the latest versions.

## Release v1.50.1.4
* Implemented Table extension AddSeparatorRow to add a separator based on the knowns column widths.
* Minor library cleanup.

## Release v1.50.1.4
* Implemented ApplyConfiguration pattern to make it easier to build large CommandApps with many defined commands.
* ICommandConfiguration allows you do define groups of commands that are configured more cleanly together.
* The ApplyConfiguration extension method lets to run each ICommandConfiguration implementation.
* Implemented HistoryTextPrompt&lt;T&gt; that collects console input and converts it to type of T. Adds the ability to remember past command entries similar to command prompt history behavior.
	* Replicated basic TextPrompt&lt;T&gt; to enter text and process special keys like arrow left, right, backspace, insert.
	* Added support for setting and accepting default text when no text is entered.
	* Added support for choice list and picking a value from that, including auto-complete from the list items.
	* Added history functionality to use arrow up key to move to past entries that were entered.
	* Added arrow down key to move the next entry it previous entries history list.
 
## Release v1.50.1.3
* Implemented InteractiveCommandBase to build an interactive command prompt that parses input string and runs other registered commands.
* Added sample to show how to build an interactive prompt.
* Added TypeResolverExtensions methods (GetService&lt;T&gt; and GetRequiredService&lt;T&gt;) to simplify resolution and align it with IServiceProvider extensions.
* Added unit tests for new functionality.

## Release v1.50.1.2
* Added ISupportLifetimes and ITypeRegistrar extension method WithLifetimes to incorporate strongly-typed registration extension methods.
* Implemented ISupportLifetimes on DependencyInjectionTypeRegistrar and LamarTypeRegistrar.
* Implemented LifetimeExtenion generic methods RegisterSingleton, RegisterScoped, and Register Transient to allows services to be added with different ServiceLifetimes.
* Added ability to set default ServiceLifetime for containers that support lifetimes: DITypeRegistrar, LamarTypeRegistrar, and LightInject.
* Added unit tests for new functions.

## Release v1.50.1
* Split off non-Microsoft.Extensions.DependencyInjection frameworks to a separate package: D20Tek.Spectre.Console.Extensions.MoreContainers.
* Minimize the dependencies on the core package: D20Tek.Spectre.Console, so other DI frameworks are not included unnecessarily.
* Changing versioning to match Spectre.Console more clearly.
* Added unit tests for this change and remaining untested areas.
* Added NullRemainingArguments class to help in testing commands when user doesn't care about arguments.
* Added support to test fakes for async delegate methods.
 
## Release v1.2.10
* Updated to target .NET 9.
* Updated Spectre.Console dependencies to 0.50.0.
* Updated all other dependent packages to their latest versions.

## Release v1.2.1
* Updated to target .NET 8.
* Updated all dependencies for projects.
* Fixed breaking changes in Spectre.Console.Cli.
* Deprecated SimpleInjector type registrar.

## Release v1.1.3
* Upgraded projects to .NET 7
* Upgraded to latest Spectre.Console

## Release v1.0.7
* Implemented CommandAppTestContext to simplify running individual commands within the CommandApp infrastructure.
* Implemented CommandAppBuilderTestContext to simplify running commands for apps that are based on the CommandAppBuilder pattern.
* Implemented CommandConfigurationTestContext to validate your CommandApp's configuration matches what you expect.
* Implemented CommandAppE2ERunner to run the Main method of any command-line app with specified arguments.
* Several helper classes (TestConsole, CommandMetadata, FakeCommandConfigurator, etc) to assist in testing and validation.

## Release v1.0.6
* Added optional parameter to all With*Container extension methods to allow container to be passed to CommandAppBuilder.
* If no optional container passed, we still create a new instance of the appropriate container.
* New unit tests to validate providing optional containers.

## Release v1.0.5
* Implemented Lamar type registrar and resolver with unit tests.
* Implement CommandAppBuilder extension method for Lamar container with unit test.
* Sample project for Lamar DI integration.

## Release v1.0.4
* Implemented Autofac type registrar and resolver with unit tests.
* Implement CommandAppBuilder extension method for Autofac.
* Extension method unit tests.
* Sample project for Autofac integration.
* Implemented LightInject type registrar and resolver with unit tests.
* Implement CommandAppBuilder extension method for LightInject with unit test.
* Sample project for LightInject integration.

## Release v1.0.3
* Implemented SimpleInjector type registrar and resolver with unit tests.
* Created sample console project for SimpleInjector integration.
* Created CommandAppBuilder as new mechanism for creating, configuring, and running Spectre.Console CommandApps.
* Migrated all sample apps from DI factories to the new builder pattern.
* BREAKING CHANGE: Removed DI framework specific factory classes and old StartupBase&lt;T&gt; class.
* Added WithDefaultCommand method to replace Build&lt;T&gt; method... remove duplicate Build methods.
* Updated all samples to use WithDefaultCommand.
* Added test coverage for CommandAppBuilder and its extension methods.

## Release v1.0.2
* Created Ninject DI integration for type registrar and resolver.
* Added sample project for Ninject.Cli to show how to integrate.
* Added unit tests to cover NinjectTypeRegistrar and NinjectTypeResolver.
* Refactored StartupBase to be generic for different types of DI frameworks.
* Added NinjectFactory to encapsulate boilerplate startup code, with unit tests.
* Created generic CommonDIFactory to encapsulate the common creation and configuration logic.
* Updated both DI factories to use the common class.

## Release v1.0.1
* Initial project for Spectre.Console extensions.
* First extension for dependency injection using Microsoft.Extensions.DependencyInjection framework.
* Added basic unit test projects.
* Added DependencyInjectionFactory to simply create configured CommandApp instances.
* Added sample projects that use DI: Basic.Cli and DependencyInjection.Cli.
* Build actions for CI/CD, official build in main, and package releases.
