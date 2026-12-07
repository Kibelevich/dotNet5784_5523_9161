# Architecture Overview

## Design

The application is organized into distinct layers. Each layer has a focused responsibility, allowing the presentation, business logic, and persistence concerns to remain separated.

## Layers

### Presentation Layer — PL

The WPF application provides the desktop interface for working with engineers and tasks. It communicates with the business layer rather than accessing the storage implementations directly.

### Business Logic Layer — BL

The business layer contains the application-facing operations and business objects for engineers, tasks, and milestone-related functionality. It coordinates domain operations and uses the DAL contracts to retrieve and persist data.

### Data Access Abstractions — DalFacade

DalFacade defines the shared data objects and interfaces used by the data-access implementations. It also contains the factory and configuration entry points used by the application.

### Data Access Implementations

The solution includes two implementations of the same DAL contracts:

- **DalList** — stores data in in-memory collections.
- **DalXml** — persists data using XML files.

The shared interfaces allow the business layer to work with either implementation without depending directly on its storage details.

## Domain model

The main domain concepts are:

- **Engineer:** an engineer profile with contact details and experience information.
- **Task:** a work item with descriptive information, effort and date fields, status-related information, and an optional engineer assignment.
- **Dependency:** a relationship between tasks that captures prerequisite work.
- **Milestone:** a milestone-related business concept represented within the business layer.

## Initialization

The `DalTest` project contains `Initialization.Do()`, which obtains the configured DAL through the factory and creates sample engineers, tasks, and dependencies. This supports initializing the application with demonstration data.

## Project map

| Project | Architectural role |
|---|---|
| `PL` | Presentation |
| `BL` | Business logic |
| `DalFacade` | Data contracts, domain data objects, and configuration |
| `DalList` | In-memory persistence |
| `DalXml` | XML persistence |
| `DalTest` | Sample data initialization |
| `BITest` | Business-layer console project |
| `Stage0` | Earlier project stage |

## Technology baseline

The repository preserves the framework versions used in the original coursework: .NET 7 for the main application projects and .NET 6 for `Stage0`. The WPF presentation project targets Windows.
