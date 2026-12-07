# Architecture Notes

## Scope

This document describes the structure currently present in the repository. It is not a specification for unfinished functionality.

## Layer boundaries

- **PL (Presentation Layer):** WPF windows and interaction handlers. It references the business layer and the sample-data initializer.
- **BL (Business Logic):** business objects and operations for engineers, tasks, and milestones.
- **DalFacade:** shared data objects, DAL interfaces, and the factory/configuration entry point.
- **DalList:** an in-memory implementation of the DAL interfaces.
- **DalXml:** an XML-file-backed implementation of the same DAL interfaces.

The business layer depends on the DAL abstractions and can be configured to use either DAL implementation. This separation makes the storage implementation replaceable without coupling the WPF screens directly to XML or in-memory storage.

## Main domain concepts

- **Engineer:** a person who may be assigned to tasks and has an experience level.
- **Task:** a work item with descriptive fields, effort and date information, status-related fields, and an optional engineer assignment.
- **Dependency:** a relationship indicating that one task depends on another.
- **Milestone:** represented in the business layer through task-related structures. The overall project-scheduling workflow is incomplete.

## Data initialization

`DalTest.Initialization.Do()` obtains the configured DAL from the factory and creates sample engineers, tasks, and dependencies. The initializer uses random values and should be treated as development/demo data generation, not as a repeatable production seed or database migration.

## Known boundaries and limitations

- The WPF application targets `net7.0-windows`; the non-UI projects target `net7.0`.
- The legacy `Stage0` project targets `net6.0`.
- XML paths are configured using relative paths; execution from a different working directory may require attention.
- `BITest` is currently a console project and does not yet contain an automated unit-test suite.
- Milestone/scheduling behavior is not complete and is not described here as a finished feature.

## Suggested next engineering steps

1. Add focused automated tests for the existing BL and both DAL implementations.
2. Verify that the DAL implementations have matching behavior for the same CRUD scenarios.
3. Address confirmed correctness issues in small, independently reviewable changes.
4. Revisit path handling and sample-data initialization after confirming the expected runtime working directory.
