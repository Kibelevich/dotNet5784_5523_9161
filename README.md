# Task & Engineer Management System

A C# desktop application built with WPF as part of a .NET coursework project (2023–2024). The system brings together engineer and task management, task dependencies, and a layered architecture with interchangeable data-access implementations.

## Project overview

The application is designed to manage the core entities involved in organizing work:

- **Engineers** – records containing contact details, experience level, and cost information.
- **Tasks** – work items with descriptions, aliases, effort estimates, dates, status information, and optional engineer assignment.
- **Dependencies** – relationships between tasks, represented and managed through the data-access layer.
- **Milestones** – milestone-related business objects and operations within the business layer.

The WPF desktop application provides screens for managing engineers and tasks, filtering records, and initializing sample data.

## Technologies

- **C#**
- **.NET 7** – main application projects
- **WPF** – desktop user interface
- **XML / LINQ to XML** – file-based data persistence
- **Visual Studio** – solution and project organization

The solution retains the original target frameworks used when the project was developed: .NET 7 for the main application and .NET 6 for the earlier `Stage0` project.

## Architecture

The solution follows a layered design that separates the user interface, business rules, and data storage.

```mermaid
flowchart TD
    PL[Presentation Layer - WPF]
    BL[Business Logic Layer]
    API[DAL Abstractions - DalFacade]
    LIST[DalList - In-memory storage]
    XML[DalXml - XML persistence]
    PL --> BL
    BL --> API
    API --> LIST
    API --> XML
    INIT[DalTest - Sample data initialization]
    INIT --> API
```

### Solution structure

| Project | Responsibility |
|---|---|
| `PL` | WPF desktop user interface |
| `BL` | Business logic and business objects |
| `DalFacade` | Data objects, interfaces, and DAL factory/configuration |
| `DalList` | In-memory implementation of the DAL |
| `DalXml` | XML-based implementation of the DAL |
| `DalTest` | Initialization of sample engineers, tasks, and dependencies |
| `BITest` | Console project referencing the business layer |
| `Stage0` | Earlier-stage project |

## Running the application

### Prerequisites

- Windows
- Visual Studio 2022 with the **.NET desktop development** workload
- .NET 7 SDK
- .NET 6 SDK when building the complete solution, including `Stage0`

### Run locally

1. Clone this repository.
2. Open `dotNet5784_5523_9161.sln` in Visual Studio.
3. Restore NuGet packages.
4. Set `PL` as the startup project.
5. Build and run the application.

The XML data and configuration files are located in the `xml` directory and are accessed through the DAL configuration.

## Sample data

The main window provides an **Init DB** action. It invokes `DalTest.Initialization.Do()` to populate the configured data-access implementation with sample engineers, tasks, and dependencies.

## Engineering concepts demonstrated

- Layered architecture and separation of concerns
- Object-oriented programming and interface-based design
- Abstraction of data-access operations
- Interchangeable in-memory and XML persistence implementations
- LINQ-based data processing
- WPF desktop application development
- Modeling relationships and dependencies between work items

## Documentation

For a closer look at the solution structure and the responsibilities of each layer, see [Architecture Notes](docs/ARCHITECTURE.md).
