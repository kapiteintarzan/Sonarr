---
name: sonarr-architecture
description: Architecture map of the Sonarr repo - backend layering (Sonarr.Api.V3/V5 controllers, NzbDrone.Core domain services, DryIoc DI conventions, BasicRepository, FluentMigrator migrations), frontend domain folders (React + TS + Vite, useApiQuery, zustand, CSS modules), routes, and NUnit test layout. Use when working on any backend service, API endpoint, database schema change, or frontend feature in this repo.
---

# Sonarr Architecture

Orientation map for the Sonarr codebase. Verified against the repo (v4.0.0); if the structure changes, update this skill.

## Top level

- `src/` - .NET backend. Solution: `src/Sonarr.sln` (platforms `Posix`/`Windows`; use `Posix` on macOS/Linux).
- `frontend/` - React 18 + TypeScript + Vite UI. Dev server on port 8959; Debug backend builds proxy UI requests to it.
- `_output/`, `_tests/`, `node_modules/` - build artifacts only, never edit.

## Backend projects

| Project | Role |
| --- | --- |
| `Sonarr.Http` | REST framework: controller bases, route attributes (`[RestPutById]`, ...), pagination, `BadRequestException` |
| `Sonarr.Api.V3` | V3 API: controllers + resource classes + mappers (block-scoped namespaces, `IActionResult` style) |
| `Sonarr.Api.V5` | V5 API: same domain split, file-scoped namespaces, typed `Results<Ok<T>, BadRequest>` returns |
| `NzbDrone.Core` | All domain logic, organized in domain folders: `Tv`, `Download`, `Indexers`, `Notifications`, `Parser`, `DecisionEngine`, `MediaFiles`, `Datastore`, ... |
| `NzbDrone.Common` | Utilities, messaging, environment info, DryIoc composition extensions |
| `NzbDrone.Host` | Startup wiring (`Bootstrap.cs`), ASP.NET host |
| `NzbDrone.SignalR` | Real-time message broadcasting |

Naming quirk: folders are `NzbDrone.*` but assemblies/projects are `Sonarr.*` (folder `NzbDrone.Core` -> `Sonarr.Core.csproj` -> assembly `Sonarr.Core`).

## Request flow

HTTP -> controller (`Sonarr.Api.V3`/`V5`) -> domain service (`NzbDrone.Core`) -> repository (`BasicRepository<T>`) -> SQLite/Postgres.

Controllers map domain models to resource DTOs (`MapToResource` / resource mappers). Real-time updates go through SignalR: controllers extend a `*ControllerWithSignalR` base and inject `IBroadcastSignalRMessage`.

## DI - convention based, no manual registration

DryIoc container. `Bootstrap.ASSEMBLIES` (`src/NzbDrone.Host/Bootstrap.cs`) lists the scanned assemblies: `Sonarr.Host`, `Sonarr.Core`, `Sonarr.SignalR`, `Sonarr.Api.V3`, `Sonarr.Api.V5`, `Sonarr.Http`. `AutoAddServices` (`src/NzbDrone.Common/Composition/Extensions.cs`) registers everything in them:

- interfaces -> **singleton** (convention: one implementation per interface)
- concrete classes -> **transient**

To add a service: define interface + implementation inside a scanned assembly and constructor-inject it. No registration code. `IEnumerable<T>` collections (indexers, download clients) resolve all implementations automatically.

## Events and commands

- Domain events: implement `IHandle<TEvent>` (`NzbDrone.Core.Messaging.Events`).
- Commands: implement `IExecute<TCommand>` (`NzbDrone.Core.Messaging.Commands`); the command executor resolves by command type.

## Data layer

- Models are POCOs; repositories extend `BasicRepository<T>` (`src/NzbDrone.Core/Datastore`).
- Migrations live in `src/NzbDrone.Core/Datastore/Migration/` as `NNN_snake_case_description.cs`. Highest number currently in use: **241**. Template:

```csharp
using FluentMigrator;
using NzbDrone.Core.Datastore.Migration.Framework;

namespace NzbDrone.Core.Datastore.Migration
{
    [Migration(242)]
    public class add_my_thing : NzbDroneMigrationBase
    {
        protected override void MainDbUpgrade()
        {
            Create.TableForModel("MyThings")
                .WithColumn("SeriesId").AsInt32()
                .WithColumn("Name").AsString().Nullable();
        }
    }
}
```

- `TableForModel` derives columns from the model class. Both SQLite and Postgres runner packages are referenced - migrations must be valid on **both** engines.
- Migration tests: extend `MigrationTest<TMigration>` (`src/NzbDrone.Core.Test/Framework`), categories `DbMigrationTest`/`DbTest` (need a database).

## API conventions

- V3: `[V3ApiController]`, block namespaces, classic `IActionResult`/`List<TResource>` returns.
- V5: `[V5ApiController]`, file-scoped namespaces, `Results<Ok<List<T>>, BadRequest>` typed results, `[FromQuery]` subresource enums.
- The frontend currently calls `/api/v5` (`apiRoot` in `frontend/src/Utilities/Fetch/fetchJson.ts`). New endpoints should target **V5** unless there is a reason not to.
- REST helpers come from `Sonarr.Http.REST` / `Sonarr.Http.REST.Attributes`.

## Frontend conventions

- Domain folders under `frontend/src/<Domain>/` mirror backend domains (`Episode`, `Series`, `Quality`, `Calendar`, `Settings`, ...). Shared code in `frontend/src/Helpers`, `Components`, `Utilities`.
- Routes are registered in `frontend/src/App/AppRoutes.tsx`.
- Imports are non-relative from the `frontend/src` root (e.g. `import useApiQuery from 'Helpers/Hooks/useApiQuery'`), resolved via `frontend/tsconfig.json`.
- Data fetching: `useApiQuery` / `useApiMutation` helpers (react-query) with `path` relative to the API root; auth (`X-Api-Key`) is handled by the helpers.
- UI state: zustand stores colocated in the domain folder (e.g. `episodeOptionsStore.ts`). Global app state in `frontend/src/App/appStore.ts`.
- Components: `PascalCase.tsx` colocated with `Component.module.css`. The typed declarations `*.module.css.d.ts` are **generated** by `yarn types:css` (run as part of `yarn typecheck`) and are gitignored - never hand-edit or commit them. Re-run typecheck after adding/changing CSS modules.

## Tests

- Stack: NUnit + FluentAssertions + Moq + NBuilder (`Builder<T>.CreateNew()`).
- Test projects mirror `src/` projects (`src/NzbDrone.Core.Test` <-> Core, ...); assembly names are `Sonarr.*.Test` and land in `_tests/net10.0/` after a build.
- Fixtures are `*Fixture.cs` classes extending `CoreTest<TSubject>` (`src/NzbDrone.Core.Test/Framework`), which wires the subject under test with mocks. `DbTest` for database-backed tests; `ContainerFixture` (`src/NzbDrone.Host.Test`) builds the full DI container for integration-style tests.
- Categories: default unit-test runs exclude `ManualTest`, `IntegrationTest`, `AutomationTest` (see AGENTS.md). `DbTest`/`DbMigrationTest` require a database.

## Where do I add...?

| Change | Where |
| --- | --- |
| New API endpoint | controller + resource in `Sonarr.Api.V5/<Domain>/`, service method in `NzbDrone.Core/<Domain>/` |
| New domain service | interface + impl in `NzbDrone.Core/<Domain>/` (auto-registered) |
| Schema change | new `NNN_*.cs` migration + model/repository updates |
| React to a domain event | `IHandle<TEvent>` in the consuming service |
| Background/recurring work | `IExecute<TCommand>` + command registration in the domain's `Commands` folder |
| New UI feature | `frontend/src/<Domain>/` components + store/hook, route in `AppRoutes.tsx` |

## Verification

Build/test/lint commands live in AGENTS.md. The `/verify` command delegates to the `verifier` subagent, which runs the canonical loop and reports results.