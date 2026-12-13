# Universal Database Access Library (UDAL)

**Status:** Proposed for review; no implementation authorized by this document  
**Target environment:** LabVIEW 2026, 32-bit, Windows, NI Database Connectivity Toolkit  
**Initial backend candidate:** SQLite through an ODBC driver (vendor/version/bitness not yet verified)

## 1. Purpose and scope

UDAL is a reusable database access library with a stable LabVIEW API and backend-specific adapters. It owns connection mechanics, parameter transport, execution, results, transactions, errors, and cleanup. The calling application owns its schema, migrations, SQL text, and business rules. UDAL will not define application-specific table models or hide SQL behind domain operations.

The initial API is synchronous and connection-scoped. A query runs on the calling thread and returns a materialized result. A worker/service loop may be added later if a real application needs serialized access, queued work, or asynchronous operations; it is not part of the first release.

This is an architecture recommendation, not a claim that the installed toolkit/driver combination supports every proposed behavior. Experimental requirements are marked **Verify**.

## 2. Evidence and confidence labels

- **Confirmed from published documentation:** NI documents ODBC/OLE DB connectivity, parameterized-query VIs, result fetching, and freeing toolkit references. This confirms API availability in the toolkit family, not behavior for the locally installed versions.
- **Design recommendation:** Proposed public contract and internal organization below.
- **Assumption:** An explicit premise used to make a practical first design.
- **Verify:** Requires checking the installed software or running the proof of concept in section 8.

NI describes the Database Connectivity Toolkit as working with ODBC- or OLE DB-capable sources and documents a parameterized path using Create Parameterized Query, Set Parameter Value, Execute Query, and Free Object. Its `?` placeholders are positional and parameter order/count must agree with the statement. [NI toolkit overview](https://www.ni.com/en/support/downloads/tools-network/download.database-connectivity-toolkit.html), [NI parameterized statement guidance](https://download.ni.com/support/manuals/371525a.pdf#page=55), [NI toolkit API: Fetch Recordset Data](https://www.ni.com/docs/en-US/bundle/lvdct-api-ref/page/vi-lib/addons/database/recordset-llb/db-tools-fetch-recordset-data-vi.html)

The expected ODBC path is LabVIEW toolkit/ADO → OLE DB Provider for ODBC (MSDASQL) → ODBC Driver Manager → installed SQLite ODBC driver → SQLite. Microsoft documents MSDASQL as the ADO bridge to ODBC; this does not establish that it is present, registered, or compatible on the target machine. [Microsoft: OLE DB Provider for ODBC](https://learn.microsoft.com/en-us/office/client-developer/access/desktop-database-reference/microsoft-ole-db-provider-for-odbc), [Microsoft: OLE DB providers](https://learn.microsoft.com/en-us/office/client-developer/access/desktop-database-reference/ole-db-providers)

NI notes that ODBC driver and application bitness must match. As the target is LabVIEW 32-bit, the SQLite driver and any DSN used by the process must be the 32-bit installation/configuration. [NI: Database Connectivity connection error guidance](https://knowledge.ni.com/KnowledgeArticleDetails?id=kA00Z0000019MpmSAE), [NI: DSN setup](https://knowledge.ni.com/KnowledgeArticleDetails?id=kA03q000000YHeLCAW)

## 3. Recommended project structure

Keep the existing project and source-only LabVIEW files. Add UDAL as a library hierarchy in the project; avoid putting toolkit calls directly in application VIs.

```text
UDAL.lvproj
├── Application Example/                 # Optional example only; owns its SQL/schema
├── UDAL/
│   ├── Public/UDAL.lvlib                # Stable public API VIs and public typedefs
│   │   ├── Connection/                  # Open, Close, Status
│   │   ├── Query/                       # Execute, Query
│   │   └── Transaction/                 # Begin, Commit, Rollback
│   ├── Core/UDAL Core.lvlib             # Validation, common results/errors, dispatch
│   ├── Drivers/
│   │   ├── Driver Contract.lvlib        # Private backend operation contract
│   │   └── SQLite ODBC/SQLite ODBC.lvlib# Toolkit/ADO/ODBC-specific implementation
│   └── Private Types/                   # Internal-only typedefs/classes
├── Tests/
│   ├── SQLite ODBC POC.vi                # Existing POC; retain as compatibility gate
│   ├── Unit/                             # Pure validation/translation tests
│   └── Integration/                      # Real temporary SQLite database tests
└── documentation/
    └── UDAL Architecture Specification.md
```

Organize public APIs in `UDAL.lvlib` and mark implementation VIs and driver libraries private. Public connector inputs should be UDAL-owned types, not NI toolkit refnums. For the backend boundary, use a small LabVIEW class/interface contract with dynamic dispatch for open, close, status, execute, query, and transaction operations. Keep one SQLite adapter. Avoid a plugin loader, generic SQL builder, ORM, connection pool, or service process in version one. If the installed LabVIEW class/interface workflow makes the contract cumbersome, a private enum-driven dispatch layer is an acceptable first implementation, provided the public API and driver contract stay backend-neutral.

The project currently includes `Main.vi`, support code, `UI Data.ctl`, and `Tests/SQLite ODBC POC.vi`. These appear to be project scaffolding, not evidence that a driver or API is already validated. No binary VIs are part of this specification change.

## 4. Public API inventory

All VIs propagate the standard LabVIEW error cluster. Return a meaningful error status and default outputs on failure. All public calls are synchronous.

| Public VI | Responsibility |
|---|---|
| `UDAL Open Connection.vi` | Accept `UDAL Connection Config.ctl`; validate config; select driver; open the connection; return an opaque `UDAL Connection.lvclass` and status. |
| `UDAL Close Connection.vi` | Release active transaction state as defined below, free command/recordset objects, close driver connection, and invalidate the connection object. Idempotence should be preferred; verify toolkit behavior. |
| `UDAL Get Connection Status.vi` | Return `Connected`, `Disconnected`, `Faulted`, or `Closed` and an optional driver diagnostic. Avoid a round-trip health-check query by default. |
| `UDAL Execute Non Query.vi` | Execute INSERT/UPDATE/DELETE or other non-row SQL with typed parameters; return rows affected when the provider reports a reliable value, otherwise `-1`/unknown. |
| `UDAL Query.vi` | Execute SELECT (or any statement returning rows) and return a materialized `UDAL Query Result.ctl`. |
| `UDAL Begin Transaction.vi` | Start a transaction on this connection. |
| `UDAL Commit Transaction.vi` | Commit the active transaction. |
| `UDAL Rollback Transaction.vi` | Roll back the active transaction. |

Do not expose schema helpers, CRUD-by-table-name VIs, SQL templating, or application entity VIs. Do not promise SQL dialect portability: SQL belongs to the application and remains database-specific unless the application deliberately uses a shared SQL subset.

**Connection object recommendation:** use an opaque public class wire whose private data contains a private backend connection object and lifecycle state. Public methods validate state before dispatch. Document that a logical connection has one owner and that simultaneous calls on the same connection are unsupported in v1. LabVIEW object wires can be copied, so enforce invalidation/alias behavior deliberately; the exact handle ownership and destruction behavior must be designed and tested before implementation. Require explicit `Close Connection`; do not depend on VI unload or finalization for timely cleanup.

## 5. Internal VI inventory

Names are illustrative. Keep driver-specific types private to the driver library.

| Private VI / component | Responsibility |
|---|---|
| `Validate Connection Config.vi` | Validate required backend, path/connection string fields, and unsupported options before touching the driver. |
| `Create Driver.vi` | Select the SQLite adapter initially; central dispatch point for future backends. |
| `Open Driver Connection.vi` | Open native/toolkit resources and map native errors to UDAL diagnostics. |
| `Close Driver Connection.vi` | Deterministically release statement, recordset, and connection resources, preserving the first actionable error. |
| `Get Driver Status.vi` | Report tracked lifecycle state; optionally perform a separate opt-in health check in future. |
| `Validate Parameters.vi` | Check parameter type, null/type consistency, ordering, and supported sizes before execution. |
| `Build Toolkit Parameter Array.vi` | Convert UDAL parameter array to the exact parameter cluster/order expected by NI toolkit. |
| `Execute Driver Command.vi` | Prepare/bind/execute non-row SQL; free command reference even on failure. |
| `Query Driver.vi` | Execute query, read column metadata/rows, and free recordset and command references on every path. |
| `Normalize Result Cell.vi` | Convert provider variants and NULL indicators to UDAL value cells without losing type/null distinction. |
| `Begin/Commit/Rollback Driver Transaction.vi` | Invoke toolkit/provider transaction calls and maintain UDAL transaction state. |
| `Map Driver Error.vi` | Preserve native code/source/description while assigning stable UDAL error category. |
| `Ensure Connection Open.vi` | Guard all operations against closed/faulted state. |

No global database refnum, FGV connection registry, or single shared connection is recommended. State remains owned by the connection object. Internal serialization, if needed for provider thread safety, is within that driver connection and must not silently queue unrelated application work in v1.

## 6. Typedefs and data structures

Typedefs should be strict typedefs for stable enums/clusters. Keep driver handles and NI Database Toolkit refnums private.

### Public types

- **`UDAL Backend.ctl` enum:** `SQLite` (initial), with future values added only when supported. Do not expose implementation-provider names as backends.
- **`UDAL Connection Config.ctl` cluster:** backend enum; database path/connection settings; optional connection timeout; optional busy timeout if supported; optional read-only flag if supported. For SQLite use a file path rather than an arbitrary DSN string as the normal public configuration. Advanced driver-specific options belong in an explicitly named opaque options field only if needed.
- **`UDAL Connection.lvclass`:** opaque class wire; private state includes backend adapter, lifecycle enum, and transaction state. No direct driver refnum on the public connector.
- **`UDAL Connection State.ctl` enum:** `Closed`, `Connecting`, `Connected`, `In Transaction`, `Faulted`, `Closing`. Transaction state can instead be separate if it makes legal state transitions clearer.
- **`UDAL Value Type.ctl` enum:** `Null`, `Boolean`, `Int32`, `Int64`, `Float64`, `String`, `Timestamp`, `Binary`. Begin with the subset proven by the POC. SQLite’s dynamic typing and provider coercion mean these are UDAL logical types, not a claim of identical native storage types across databases.
- **`UDAL Value.ctl` cluster:** logical type enum; `Is Null` Boolean; payload variant. For a null parameter, require an explicit logical type (e.g. typed NULL String) and set `Is Null = TRUE`; never encode null as empty string, zero, or an untyped empty variant. Keep type/payload matching validation internal.
- **`UDAL Parameter.ctl` cluster:** positional index/order (or rely on array order); logical type; null flag and value payload. Prefer an array of these in the exact order of SQL `?` placeholders. Do not require parameter names in v1.
- **`UDAL Column Info.ctl` cluster:** column name; logical type if provider metadata yields one reliably, otherwise `Unknown`; nullable/size metadata only where reliably available.
- **`UDAL Query Result.ctl` cluster:** ordered column metadata array; rows as array-of-rows, each row an array of `UDAL Value`; row count; optional affected-row count (`-1` means unavailable). Empty SELECT is zero rows with column metadata preserved.
- **`UDAL Error Detail.ctl` cluster (optional alongside LabVIEW error cluster):** stable UDAL category, backend name, native code, native source, native description, operation name. Avoid connection secrets and full credential-bearing connection strings in messages/logs.

### Internal types

- Private driver handle/class hierarchy containing NI toolkit connection, command, and recordset refnums.
- Driver capability record for optional features such as transactions, parameterized commands, generated identity values, and reliable affected-row count. Capabilities must be set from verified adapter behavior, not assumed globally.
- Private translated error record retaining both UDAL and provider diagnostics.

## 7. Connection, queries, transactions, and errors

### Connection ownership and lifecycle

The caller opens one connection and owns its close point, typically a `Close`/cleanup path around its database work. A connection is not implicitly shared across application loops. Calls on a connection are synchronous and sequential. The UDAL object owns all toolkit COM/ADO references created for it. Every query owns short-lived command/recordset references and frees them in `finally`-equivalent cleanup paths; connection close releases the long-lived connection. Connection failure moves state to `Faulted` or `Disconnected` as appropriate; only successful open returns `Connected`.

Explicitly document behavior for copied connection wires. Preferred contract: copies refer to the same logical connection, operations are serialized, and closing any alias makes all aliases invalid. If that cannot be implemented without global reference bookkeeping, make the API ownership pattern linear by documentation and avoid encouraging wire duplication. This is a design point to settle with a LabVIEW prototype before committing public connector types.

### Parameterized execution

Public calls take SQL and an ordered array of typed parameters. The SQLite adapter translates to NI toolkit parameter-array/command calls. SQL values must never be concatenated into SQL text. Identifiers such as table/column names generally cannot be parameter markers; applications must choose/validate those separately. Use `?` positional placeholders as the initial contract because NI documentation demonstrates them and ODBC uses parameter markers; verify the whole toolkit → MSDASQL → driver chain supports all required types and repeated execution.

NI documents toolkit parameter types including string, long, single, double, date/time, and binary and has a polymorphic Set Parameter Value VI. The exact mapping of LabVIEW Boolean, signed 64-bit integers, typed NULL, timestamps, and binary across the installed toolkit and SQLite ODBC driver is **not confirmed**. The POC should exercise each type that the initial public type enum will advertise. If a type cannot be transported safely, reject it clearly or defer it from v1 rather than silently stringifying it.

### Query result and NULL semantics

Return a fully materialized result for simple ownership and deterministic resource release. Each cell carries both type and null flag; a NULL cell has no meaningful payload. Do not use a magic string or sentinel number to represent SQL NULL. Preserve column order and names; report unknown provider type explicitly. Test NULL versus empty string, NULL versus zero, and SQL NULL in each supported parameter/result type.

Materialization uses memory proportional to result size. This is an accepted first-version limitation. If large result sets are a demonstrated need, add a separately designed cursor/streaming API later; do not return a toolkit recordset reference through the public API.

### Transactions

Transactions are explicit and connection-scoped. Initial contract allows at most one active transaction per connection; no nested transactions or savepoints in v1. Calls outside a transaction use provider default/autocommit behavior, **subject to verification**. `Begin` while active and `Commit`/`Rollback` while inactive return a UDAL state error.

Connection close with an active transaction must attempt rollback, then release resources, and return cleanup errors without hiding an earlier application error. Verify rollback-on-close/provider behavior in the POC; UDAL should request rollback explicitly rather than rely on implicit provider cleanup. If commit fails, retain/report transaction state as uncertain or active based on observed provider behavior; do not claim it committed. SQLite locking, transaction isolation, and busy-timeout behavior remain adapter documentation, not cross-backend promises.

### Error handling

Use the standard LabVIEW error cluster for control flow. Add UDAL category and preserve provider native code, source, and description. Suggested categories: `Configuration`, `DriverUnavailable`, `Connection`, `InvalidState`, `Parameter`, `Execution`, `ResultConversion`, `Transaction`, `Cleanup`, `UnsupportedFeature`. Never discard a useful original error during cleanup; aggregate or append cleanup diagnostics while preserving the primary failure.

Treat error codes as provider-specific; do not parse localized message strings for control logic. A failed command must not leave an undisposed recordset/command. If cleanup itself fails, report both the operation error and cleanup error. Do not log raw credentials or sensitive bound values.

## 8. SQLite connectivity proof-of-concept plan

The POC is a go/no-go gate before selecting NI Database Connectivity Toolkit + SQLite ODBC as the v1 implementation. Record software versions and machine configuration in test notes; the exact ODBC vendor/version is currently unknown.

### Questions to answer first

1. Which SQLite ODBC driver is installed (vendor, product/version, driver name, 32-bit/64-bit, installation path, and bundled SQLite library/version)? Is there a 32-bit build usable by the LabVIEW 32-bit process?
2. Is the driver registered in the 32-bit ODBC Driver Manager and visible to the 32-bit ODBC Data Source Administrator? Can a 32-bit non-LabVIEW client open the same temporary database?
3. Does the required OLE DB Provider for ODBC (MSDASQL) exist and load in the target process? Does NI `DB Tools Open Connection.vi` accept the chosen DSN or DSN-less connection string through its ADO path?
4. Can the toolkit prepare and execute parameterized SQLite SQL using `?` markers? Which type mappings work for strings, integer widths, floating point, date/time, binary, and NULL?
5. Can the toolkit fetch metadata and values without corrupting Unicode, empty strings, NULLs, integers, or binary data? Does it report empty SELECTs correctly?
6. Are `Begin`, `Commit`, and `Rollback` available through the toolkit/provider path, and do they have the expected SQLite semantics? What happens on close with an active transaction?
7. Are affected-row counts reliable? Can errors distinguish connection failures, SQL errors, constraint errors, and lock/busy timeouts?
8. What deployment/install requirements does the chosen driver add, and how will an application verify its presence without silently installing/configuring a system DSN?

### Minimal experiments

Use a disposable SQLite file in a temporary test directory. Run through 32-bit LabVIEW and the toolkit’s Advanced VIs; test DSN and DSN-less forms only if supported/documented by the installed driver.

1. Record LabVIEW version/bitness, Toolkit version, Windows version, driver name/vendor/version/bitness/path, SQLite library version, ODBC registration, and connection string with secrets removed.
2. Open, query `SELECT sqlite_version()`, create a temporary test table, and close. Repeat after LabVIEW restart.
3. INSERT parameterized string (including Unicode and apostrophe), integer, float, binary, and typed NULL values; SELECT them back and compare type, exact content, and null flags. Include empty string and zero controls.
4. Test parameter count mismatch, unsupported type, SQL syntax error, duplicate key/constraint error, and non-existent/unwritable path. Confirm useful native diagnostics and cleanup.
5. Test zero-row SELECT metadata, multi-row SELECT order, large text/binary value, and an intentionally larger result to characterize memory/materialization behavior.
6. Test update/delete affected counts, then BEGIN → write → ROLLBACK and BEGIN → write → COMMIT. Reopen the file and verify persistence. Test close during active transaction.
7. Open two connections to the same file, hold a write lock, and characterize busy/timeout behavior; test read-only mode if it will be public.
8. Package/deployment smoke test on a clean 32-bit LabVIEW runtime target if deployment is in scope; confirm driver registration and bitness prerequisites.

**Decision:** Adopt toolkit + ODBC only if the required parameter types, NULL semantics, results, cleanup, and transactions pass on the actual 32-bit environment and the driver deployment story is acceptable. If not, retain the public API and evaluate a SQLite-specific LabVIEW library/native binding as an alternate adapter behind the same boundary.

## 9. Testing strategy

Testing is planned; no tests are run as part of this architecture document.

- **Pure unit tests:** configuration validation; legal/illegal lifecycle transitions; parameter ordering/type checks; NULL normalization; error mapping; result-shape invariants. These should not require a driver.
- **SQLite integration tests:** execute against a fresh temporary database per test; cover all POC cases, CRUD, transactions, connection close, concurrent-connection lock behavior, and cleanup after errors.
- **Compatibility tests:** maintain a versioned record for LabVIEW 2026 32-bit, installed Toolkit build, Windows version, exact ODBC driver build/bitness, and SQLite library. Re-run when any component changes.
- **Future adapter contract tests:** run the same backend-neutral behavior suite against each adapter, with capability-gated tests where vendors differ.
- **Application example:** small example owns its own schema and SQL, demonstrates open/query/execute/transaction/error/close, and does not shape the UDAL public API around a particular schema.

## 10. Technical limitations and risks

| Risk | Effect / response |
|---|---|
| Unknown driver identity and bitness | Connectivity cannot be assumed; complete the POC inventory and 32-bit checks first. |
| ADO/OLE DB/ODBC compatibility layer | Driver may work from an ODBC client yet fail through MSDASQL/ADO or toolkit; POC must use the actual LabVIEW VIs. |
| Driver-specific parameter conversions | Values/NULL may be coerced or rejected; advertise only tested mappings. |
| SQLite dynamic typing | Column type inference can be incomplete; preserve raw value type when possible and expose `Unknown`. |
| Provider cursor/result behavior | Large queries may consume substantial memory; v1 materializes results and has no cursor API. |
| Connection aliasing/thread safety | LabVIEW class copies can share underlying resources; document single-owner sequential use and validate close semantics. |
| SQLite file locking | Multiple writers and external processes can cause busy/locked failures; expose clear errors and verify timeout options. |
| SQL dialect differences | A stable API does not make SQL portable; applications own SQL and backend-specific syntax. |
| Driver installation/deployment | The target system may need a matching bitness driver and registration; installation cannot be assumed. |
| Toolkit/provider lifecycle | Leaked COM/ADO references can hold file locks; use deterministic cleanup and failure-path integration tests. |

## 11. Implementation roadmap

1. **Review and approve this architecture.** Resolve the public connection ownership/aliasing contract and initial type set.
2. **Inventory environment.** Record installed NI Toolkit build and exact SQLite ODBC vendor/version/bitness; verify 32-bit DSN/driver visibility.
3. **Complete the POC.** Exercise connection, typed parameters, NULLs, result retrieval, transactions, errors, cleanup, and deployment requirements; make the go/no-go decision.
4. **Freeze v1 public typedefs and connector panels.** Do this only after POC findings, especially for types and connection aliasing.
5. **Implement the internal driver contract and SQLite adapter.** Keep toolkit refs private; guarantee cleanup on error paths.
6. **Implement public API and pure validation.** Preserve public API independence from NI toolkit types.
7. **Add automated/unit and integration coverage plus a minimal example.** Verify support matrix and documentation against the tested software versions.
8. **Review release/deployment packaging.** Document required driver installation, bitness, connection configuration, and known SQLite behavior.

No LabVIEW VI generation or modification is included in this task. Implementation begins only after architecture review and approval.

## References

- [NI Database Connectivity Toolkit overview](https://www.ni.com/en/support/downloads/tools-network/download.database-connectivity-toolkit.html)
- [NI Database Connectivity Toolkit User Manual: parameterized statements](https://download.ni.com/support/manuals/371525a.pdf#page=55)
- [NI API: DB Tools Fetch Recordset Data VI](https://www.ni.com/docs/en-US/bundle/lvdct-api-ref/page/vi-lib/addons/database/recordset-llb/db-tools-fetch-recordset-data-vi.html)
- [NI: Database Connectivity Toolkit connection error guidance](https://knowledge.ni.com/KnowledgeArticleDetails?id=kA00Z0000019MpmSAE)
- [NI: Creating a DSN for the toolkit](https://knowledge.ni.com/KnowledgeArticleDetails?id=kA03q000000YHeLCAW)
- [Microsoft: OLE DB Provider for ODBC](https://learn.microsoft.com/en-us/office/client-developer/access/desktop-database-reference/microsoft-ole-db-provider-for-odbc)
- [Microsoft: OLE DB providers and ODBC bridging](https://learn.microsoft.com/en-us/office/client-developer/access/desktop-database-reference/ole-db-providers)
