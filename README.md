# Universal Database Access Library (UDAL)

**Version 1.0.0**

A reusable LabVIEW library providing a consistent, backend-independent interface for database access.

---

## Table of Contents

1. [Overview](#overview)
2. [Key Features](#key-features)
3. [Supported Database Backends](#supported-database-backends)
4. [Architecture](#architecture)
5. [Public API](#public-api)
6. [Repository Structure](#repository-structure)
7. [Requirements](#requirements)
8. [Example Application](#example-application)
9. [Design Philosophy](#design-philosophy)
10. [Version 1.0.0](#version-100)
11. [License](#license)

---

## Overview

The Universal Database Access Library (UDAL) is a LabVIEW library designed to simplify database connectivity and SQL execution in LabVIEW applications.

UDAL provides a common public API for establishing database connections, executing SQL statements, retrieving query results, and managing database transactions.

The library separates application-level database operations from backend-specific connection management and implementation details. This architecture provides a foundation for supporting multiple database systems through a consistent interface.

Version 1.0.0 introduces SQLite as the initial supported database backend.

[Back to top](#universal-database-access-library-udal)

## Key Features

- **Connection Management** – Open and close database connections through a common API.
- **Backend Abstraction** – Use a consistent connection interface without exposing backend-specific connection references to application code.
- **SQL Execution** – Execute SQL statements that modify database contents and retrieve query results.
- **Parameterized Queries** – Support parameterized SQL execution to separate query statements from supplied values.
- **Transaction Management** – Begin, commit, and roll back database transactions.
- **Connection Registry** – Internally manage active database connections using unique connection identifiers.
- **Error Handling** – Propagate LabVIEW errors and provide additional backend-specific diagnostic information.
- **Extensible Architecture** – Provide a foundation for integrating additional database backends.

[Back to top](#universal-database-access-library-udal)

## Supported Database Backends

| Database Backend | Support |
|---|---|
| SQLite | Implemented |
| Microsoft SQL Server | Planned |
| Other database systems | Future consideration |

SQLite is an embedded database engine. It stores database information in a file and does not require a separate database server process.

[Back to top](#universal-database-access-library-udal)

## Architecture

UDAL uses a layered architecture that separates its public API from backend-specific implementation details.

### Public API Layer

Applications interact with UDAL through its public VIs. These VIs provide a consistent interface for database operations without requiring applications to manage native database connection references.

### Private Implementation Layer

The private implementation layer manages backend-specific operations, including:

- Native database connection handling.
- Connection registration and lookup.
- Connection lifecycle management.
- Backend-specific SQL execution.
- Backend-specific error handling.

Applications interact with database connections through UDAL's backend-neutral connection interface rather than directly accessing native database connection references.

[Back to top](#universal-database-access-library-udal)

## Public API

The initial public API provides the following database operations:

| VI | Description |
|---|---|
| `DB Open Connection.vi` | Opens a database connection and returns a UDAL connection identifier. |
| `DB Close Connection.vi` | Closes an existing database connection. |
| `DB Execute Query.vi` | Executes SQL queries and returns query results. |
| `DB Execute Non-Query.vi` | Executes SQL statements without returning a result set. |
| `DB Begin Transaction.vi` | Begins a database transaction. |
| `DB Commit Transaction.vi` | Commits the active transaction. |
| `DB Rollback Transaction.vi` | Rolls back the active transaction. |

The API is designed to keep backend-specific connection details internal to UDAL while providing applications with a consistent interface.

[Back to top](#universal-database-access-library-udal)

## Repository Structure

The repository is organized into the following directories and files:

```text
Universal Database Access Library/
│
├── Examples/
│   └── UDAL Example Application/
│       ├── UDAL Example Application.lvproj
│       ├── UDAL Example Main.vi
│       ├── Controls/
│       ├── Data/
│       └── Database/
│
├── Source/
│   ├── Controls/
│   ├── Private/
│   └── Public/
│
├── Tests/
│
├── .gitignore
├── README.md
├── UDAL.aliases
├── UDAL.lvlib
└── UDAL.lvproj
```

### Directory and File Descriptions

| Directory/File | Purpose |
| :--- | :--- |
| `Source/Controls` | Shared typedefs and control definitions used by UDAL. |
| `Source/Private` | Internal implementation and backend-specific functionality. |
| `Source/Public` | Public database API VIs. |
| `Tests` | Functional and integration test VIs. |
| `Examples` | Example application demonstrating UDAL usage. |
| `UDAL.lvlib` | Main LabVIEW library containing the public API, private implementation, and shared controls. |
| `UDAL.lvproj` | Main LabVIEW development project. |
| `UDAL.aliases` | LabVIEW project aliases. |
| `.gitignore` | Excludes local settings, generated files, and other files not intended for version control. |

The example application is maintained as a separate LabVIEW project and references the main UDAL library.

[Back to top](#universal-database-access-library-udal)

## Requirements

- LabVIEW 2026 (32-bit).
- NI Database Connectivity Toolkit.
- SQLite backend dependencies included with the SQLite implementation.
- Windows operating system.

Additional requirements may apply as support for other database backends is introduced.

[Back to top](#universal-database-access-library-udal)

## Example Application

UDAL includes a standalone LabVIEW example application demonstrating how an independent application can use the public API.

The example demonstrates:
- Opening and closing a database connection.
- Initializing a database table.
- Inserting records using parameterized SQL.
- Retrieving records using SQL queries.
- Displaying retrieved database records.
- Reporting database operation status and errors.

The example application uses SQLite and is maintained as a separate LabVIEW project. It references the main UDAL library rather than duplicating its implementation.

The example provides a practical starting point for developers integrating UDAL into their own LabVIEW applications.

[Back to top](#universal-database-access-library-udal)

## Design Philosophy

UDAL is intended to provide database infrastructure rather than application-specific database functionality.

The library is responsible for:
- Connection management.
- SQL execution.
- Transaction operations.
- Database error propagation.
- Backend-specific connection management.

The consuming application remains responsible for:
- Database schema design.
- Table definitions.
- SQL statements and business logic.
- Data validation.
- Application-specific data structures.
- Presentation and interpretation of query results.

This separation allows UDAL to be reused across different LabVIEW applications without requiring application-specific database logic to be incorporated into the library.

[Back to top](#universal-database-access-library-udal)

## Version 1.0.0

Version 1.0.0 establishes the initial public API and SQLite backend implementation.

The initial release provides:
- Database connection management.
- Backend-neutral connection identifiers.
- Internal SQLite connection registry.
- Parameterized SQL execution.
- Query result retrieval.
- Transaction begin, commit, and rollback operations.
- Error propagation and diagnostic handling.
- Functional tests and a standalone example application.

Additional database backends and capabilities may be introduced in future releases.

[Back to top](#universal-database-access-library-udal)

## License

UDAL is released under the [MIT License](LICENSE).

Copyright (c) 2026 Paul Rose.



