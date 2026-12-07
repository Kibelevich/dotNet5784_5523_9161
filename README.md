# Task & Engineer Management System

An academic desktop application developed as part of a .NET coursework project (2023–2024). The system demonstrates a layered C# application for managing engineers, tasks, and task dependencies, with a WPF user interface and two interchangeable data-access implementations.

> **Project status:** This repository represents the state of the coursework project. The milestone and project-scheduling logic is present but was not completed as a fully working scheduling feature. This documentation describes the implementation as it exists; it does not imply that unfinished functionality is complete.

## Overview

The application provides a desktop interface for working with:

- **Engineers** – engineer records, including name, email, experience level, and cost.
- **Tasks** – task records with descriptions, aliases, effort estimates, dates, status-related fields, and optional engineer assignment.
- **Dependencies** – relationships between tasks, stored through the data-access layer.
- **Milestones** – represented in the business layer using task records marked as milestones. Scheduling functionality is incomplete.

The WPF interface includes screens for managing engineers and tasks, filtering engineers by experience level and tasks by status, and initializing sample data.

## Technology

- C#
- .NET 7 for the main application projects
- WPF (Windows Presentation Foundation)
- XML serialization and LINQ to XML for file-based persistence
- Visual Studio solution with separate projects for the application layers

The solution also contains a legacy `Stage0` project targeting .NET 6. The original target frameworks are intentionally retained; this portfolio documentation update does not upgrade the framework versions.

## Architecture

```mermaid
flowchart TD
    PL[Presentation Layer - WPF]
    BL[Business Logic Layer]
    API[DAL Abstractions - DalFacade]
    LIST[DalList - In-memory lists]
    XML[DalXml - XML files]
    PL --> BL
    BL --> API
    API --> LIST
    API --> XML
    TEST[DalTest - Sample data initialization]
    TEST --> API
    BITEST[BITest - Console project, no automated tests yet]
    BITEST --> BL
```

### Projects

| Project | Responsibility |
|---|---|
| `PL` | WPF desktop user interface |
| `BL` | Business logic and business objects |
| `DalFacade` | Data objects, interfaces, and DAL factory/configuration |
| `DalList` | In-memory implementation of the DAL |
| `DalXml` | XML-based implementation of the DAL |
| `DalTest` | Initialization of sample engineers, tasks, and dependencies |
| `BITest` | Console project referencing the business layer; automated test coverage has not yet been implemented |
| `Stage0` | Earlier-stage project included in the solution |

## Running the application

### Requirements

- Windows
- Visual Studio 2022 with the **.NET desktop development** workload
- .NET 7 SDK
- .NET 6 SDK if you intend to build every project in the solution, including `Stage0`

### Steps

1. Clone the repository.
2. Open `dotNet5784_5523_9161.sln` in Visual Studio.
3. Allow NuGet package restore to complete.
4. Set `PL` as the startup project.
5. Build the solution and run the WPF application.

The XML implementation reads its configuration and data files using relative paths under `xml`. If you run the application from a custom working directory, verify that the configured relative paths resolve to the repository's `xml` directory.

## Sample data

The main window includes an **Init DB** action. It invokes `DalTest.Initialization.Do()`, which creates sample engineer, task, and dependency records using the configured DAL implementation.

Use this only with disposable development data. The initializer does not provide a general-purpose reset or migration process.

## Current limitations

- The project-scheduling workflow is incomplete; milestone-related code should not be interpreted as a finished scheduling engine.
- `BITest` is currently a console project with no automated test suite.
- The XML persistence implementation uses relative file paths.
- The repository retains its original .NET 6 and .NET 7 target frameworks.

These limitations are stated explicitly so the repository remains an accurate representation of the original project.

## Portfolio context

This project demonstrates experience with:

- Layered application architecture and separation of concerns
- C# object-oriented design and interfaces
- Implementing interchangeable data-access strategies
- XML persistence
- LINQ-based data processing
- WPF desktop application development

The repository is being documented and polished without changing its original technology stack or presenting unfinished features as completed.
