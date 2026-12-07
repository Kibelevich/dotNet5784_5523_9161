# Portfolio Review Notes

This file records what the repository demonstrates and what should be verified before presenting it as a polished portfolio project.

## What the codebase demonstrates

- A multi-project C# solution with distinct presentation, business, and data-access layers.
- Interface-based DAL abstractions.
- Two storage implementations: in-memory collections and XML files.
- WPF desktop application structure.
- LINQ and XML processing.
- A domain model covering engineers, tasks, dependencies, and milestone-related concepts.

## What is not yet demonstrated

- A completed project-scheduling workflow.
- Automated BL unit tests: `BITest` is currently a console project with an empty program entry point.
- A verified green build in a clean CI environment (must be confirmed by running the workflow).
- A finished test strategy covering both DAL implementations.

## Verification checklist

- [ ] Build the solution on Windows using the original .NET 6 and .NET 7 SDKs.
- [ ] Run the WPF application and verify the startup flow.
- [ ] Verify initialization using the intended DAL configuration.
- [ ] Exercise engineer and task create/read/update/delete flows.
- [ ] Check behavior for empty collections, missing IDs, and invalid dependencies.
- [ ] Confirm XML files are written to and read from the expected location.
- [ ] Add automated tests before claiming test coverage.
- [ ] Add screenshots only if they are captured from the actual running application.

## Accurate resume wording

A concise description could be:

"Developed a C#/.NET 7 WPF task-management application using a layered architecture, business-logic abstractions, and interchangeable in-memory and XML-based data-access implementations."

Use this wording only as a description of the coursework implementation; do not claim completed scheduling functionality or automated test coverage until those areas are implemented and verified.
