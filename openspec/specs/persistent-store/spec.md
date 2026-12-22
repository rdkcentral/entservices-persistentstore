# PersistentStore

## Purpose

Provide persistent, namespace-isolated key-value storage for applications running in the WPEFramework (Thunder) environment.

## Overview

The PersistentStore plugin provides persistent, namespace-isolated key-value storage for applications running in the WPEFramework (Thunder) environment. It uses a SQLite database as the persistent backend, exposes storage operations through JSON-RPC and Thunder interfaces, enforces configured size limits, and reports value changes to registered observers.

## Description

PersistentStore organizes text data by namespace and key within the device storage scope. The plugin supports creating and replacing entries, retrieving values and remaining TTL, deleting keys or namespaces, listing namespaces and keys, reporting namespace storage usage, flushing cached writes, configuring namespace storage limits, migrating legacy database files, and recovering from database corruption.

The implementation is divided into a Thunder plugin interface, a persistent implementation, and a SQLite backend:

- `PersistentStore` registers JSON-RPC methods and aggregates Thunder interfaces.
- `PersistentStoreImplementation` implements `IStore`, `IStore2`, `IStoreCache`, `IStoreInspector`, and `IStoreLimit`, and delegates device-scope operations to the SQLite backend.
- `Sqlite::Store2` manages the SQLite database, validation triggers, TTLs, storage limits, integrity checks, backups, and notifications.

## Requirements

### Requirement: Store values in device-scoped namespaces

The system SHALL create or replace a key-value entry in a namespace within the device storage scope. A namespace and key SHALL be non-empty and SHALL NOT exceed the configured maximum value size. A value SHALL NOT exceed the configured maximum value size.

#### Scenario: Set a value successfully
- **WHEN** a caller sets a non-empty namespace, key, and value within configured limits
- **THEN** the system SHALL persist the entry for the device scope
- **AND** the system SHALL return success

#### Scenario: Set an empty or oversized identifier
- **WHEN** a caller sets an empty namespace or key
- **OR** a caller sets a namespace or key longer than the configured maximum value size
- **THEN** the system SHALL reject the operation with an invalid-input-length error

#### Scenario: Set an oversized value
- **WHEN** a caller sets a value longer than the configured maximum value size
- **THEN** the system SHALL reject the operation with an invalid-input-length error

### Requirement: Retrieve persisted values

The system SHALL retrieve the value and remaining time-to-live for an existing namespace and key in the device storage scope.

#### Scenario: Retrieve a value without TTL
- **WHEN** a caller gets an existing key whose entry has no time-to-live
- **THEN** the system SHALL return the persisted value
- **AND** the system SHALL report a TTL of zero

#### Scenario: Retrieve a value with active TTL
- **WHEN** a caller gets an existing key whose TTL has not expired
- **THEN** the system SHALL return the persisted value
- **AND** the system SHALL return the remaining TTL in seconds

#### Scenario: Retrieve an expired, missing, or nonexistent value
- **WHEN** the namespace does not exist
- **THEN** the system SHALL report that the namespace does not exist
- **WHEN** the namespace exists but the key does not exist
- **THEN** the system SHALL report that the key is unknown
- **WHEN** the key exists but its TTL has expired
- **THEN** the system SHALL report that the key is unknown

#### Scenario: Retrieve TTL while system time is unsynchronized
- **WHEN** a caller requests a TTL-bound entry before system time is synchronized
- **THEN** the system SHALL report pending conditions instead of returning an unreliable TTL

### Requirement: Delete keys and namespaces

The system SHALL allow callers to delete individual keys or entire namespaces in the device storage scope.

#### Scenario: Delete an existing or missing key
- **WHEN** a caller deletes a key from an existing namespace
- **THEN** the system SHALL remove the key if it exists
- **AND** the system SHALL return success whether or not the key previously existed

#### Scenario: Delete an existing or missing namespace
- **WHEN** a caller deletes a namespace
- **THEN** the system SHALL remove the namespace and all entries contained by it
- **AND** the system SHALL return success whether or not the namespace previously existed

### Requirement: Inspect stored namespaces and keys

The system SHALL provide read-only inspection of persisted namespaces, keys, and namespace storage usage.

#### Scenario: List keys in a namespace
- **WHEN** a caller lists keys for a namespace
- **THEN** the system SHALL return the keys stored in that namespace
- **AND** it SHALL return an empty result for a namespace that does not exist

#### Scenario: List namespaces
- **WHEN** a caller lists namespaces
- **THEN** the system SHALL return each namespace present in device storage

#### Scenario: Report namespace storage sizes
- **WHEN** a caller requests storage sizes
- **THEN** the system SHALL return each namespace name together with the total length of the keys and values stored in that namespace

### Requirement: Enforce storage limits

The system SHALL enforce a configured overall storage limit, a configured maximum value size, and a configurable storage limit for each namespace.

#### Scenario: Reject a write that exceeds overall storage
- **WHEN** a write would cause total stored text data to exceed the configured maximum storage size
- **THEN** the system SHALL reject the write with an invalid-input-length error

#### Scenario: Reject a write that exceeds the namespace limit
- **WHEN** a namespace has a configured limit
- **AND** a write would exceed that namespace limit
- **THEN** the system SHALL reject the write with an invalid-input-length error

#### Scenario: Set and retrieve a namespace storage limit
- **WHEN** a caller sets a limit for a non-empty namespace
- **THEN** the system SHALL persist the namespace limit
- **AND** a subsequent query SHALL return the configured limit

### Requirement: Flush the SQLite cache

The system SHALL provide an operation that flushes pending SQLite cache writes to persistent storage.

#### Scenario: Flush successfully
- **WHEN** a caller requests a cache flush
- **THEN** the system SHALL flush the SQLite cache
- **AND** the system SHALL synchronize the database file

### Requirement: Notify observers of value changes

The system SHALL notify registered IStore and IStore2 observers when a value is written.

#### Scenario: Notify after a successful set
- **WHEN** setValue persists an entry successfully
- **THEN** the system SHALL asynchronously deliver the device scope, namespace, key, and value to registered observers
- **AND** the JSON-RPC notification SHALL be named onValueChanged

### Requirement: Migrate legacy storage

When plugin initialization finds different configured database and legacy database paths and the legacy database exists, the system SHALL migrate the legacy database file to the configured path before opening storage.

#### Scenario: Migrate legacy database
- **WHEN** the configured database path differs from the legacy path
- **AND** the legacy database exists
- **AND** the configured database does not exist
- **THEN** the system SHALL copy the legacy database to the configured path
- **AND** the system SHALL remove the legacy database file

#### Scenario: Preserve an existing configured database
- **WHEN** the configured database and legacy database names differ
- **AND** both database files exist
- **THEN** the system SHALL preserve the configured database
- **AND** the system SHALL remove the legacy database file

### Requirement: Recover from database corruption

The system SHALL perform database integrity checks and recover a corrupt SQLite database from the backup when available.

#### Scenario: Open a healthy database
- **WHEN** plugin initialization opens a database that passes SQLite integrity checking
- **THEN** the system SHALL use the database normally

#### Scenario: Detect and remove a corrupt database
- **WHEN** plugin initialization finds that a database is corrupt or not a SQLite database
- **THEN** the system SHALL remove the corrupt database file
- **AND** the system SHALL attempt recovery from the backup database

### Requirement: Configure persistent storage

The system SHALL support plugin configuration for the database path, legacy database path, maximum overall size, maximum individual value size, default namespace limit, execution mode, and startup behavior.

#### Scenario: Initialize with configured limits
- **WHEN** the plugin is initialized
- **THEN** it SHALL read path, legacy path, maximum size, maximum value size, and default namespace limit from its Thunder configuration
- **AND** it SHALL expose those settings to the SQLite backend

#### Scenario: Initialize and deinitialize in Thunder
- **WHEN** Thunder initializes the plugin
- **THEN** the system SHALL acquire its implementation interfaces and register for value and remote-connection notifications
- **WHEN** Thunder deinitialize the plugin
- **THEN** the system SHALL unregister notifications and release its implementation interfaces

## Architecture / Design

```text
JSON-RPC caller
      |
      v
PersistentStore
  |-- IStore
  |-- IStore2
  |-- IStoreCache
  |-- IStoreInspector
  `-- IStoreLimit
      |
      v
PersistentStoreImplementation
      |
      v
Sqlite::Store2
      |
      v
SQLite database
```

Plugin initialization migrates a legacy database when required, configures backend environment values, acquires the implementation interfaces, and registers for value and remote-connection notifications.

The major components are:

- `PersistentStore` provides the plugin lifecycle and JSON-RPC/Thunder interface layer.
- `PersistentStoreImplementation` implements the Thunder storage interfaces and forwards device-scope operations.
- `Sqlite::Store2` owns SQLite persistence, validation, TTL, limits, cache flushing, and notifications.
- `PersistentStoreJsonRpc.cpp` maps JSON-RPC inputs and outputs to the implementation interfaces.
- `Store2Test.cpp` provides L1 conformance evidence for the SQLite backend.

Code traceability is provided from these components to `plugin/PersistentStore.cpp`, `plugin/PersistentStoreJsonRpc.cpp`, `plugin/PersistentStoreImplementation.h`, `plugin/PersistentStoreImplementation.cpp`, `plugin/sqlite/Store2.h`, and `plugin/sqlite/l1test/Store2Test.cpp`.

## External Interfaces

- JSON-RPC methods:
  - `setValue`
  - `getValue`
  - `deleteKey`
  - `deleteNamespace`
  - `getKeys`
  - `getNamespaces`
  - `getStorageSize` (deprecated)
  - `getStorageSizes`
  - `flushCache`
  - `getNamespaceStorageLimit`
  - `setNamespaceStorageLimit`
- JSON-RPC event:
  - `onValueChanged`
- Thunder interfaces:
  - `IStore`
  - `IStore2`
  - `IStoreCache`
  - `IStoreInspector`
  - `IStoreLimit`

The plugin callsign is `org.rdk.PersistentStore`.

| Interface | Input parameters | Result or output | Example |
| --- | --- | --- | --- |
| `setValue` | `scope` (string), `namespace` (string), `key` (string), `value` (string), `ttl` (integer seconds) | Success or Thunder error type | `{"scope":"DEVICE","namespace":"application","key":"language","value":"en-US","ttl":3580}` |
| `getValue` | `scope` (string), `namespace` (string), `key` (string) | `value` (string), `ttl` (integer seconds) | `{"value":"en-US","ttl":3580}` |
| `deleteKey` | `scope` (string), `namespace` (string), `key` (string) | `null` on success | `{"scope":"DEVICE","namespace":"application","key":"language"}` |
| `deleteNamespace` | `scope` (string), `namespace` (string) | `null` on success | `{"scope":"DEVICE","namespace":"application"}` |
| `getKeys` | `scope` (string), `namespace` (string) | `keys` (array of strings) | `{"keys":["language"]}` |
| `getNamespaces` | `scope` (string) | `namespaces` (array of strings) | `{"namespaces":["application"]}` |
| `getStorageSizes` | `scope` (string) | `storageList` (array of namespace/size objects) | `{"storageList":[{"namespace":"application","size":13}]}` |
| `flushCache` | No parameters | `null` on success | `{}` |
| `getNamespaceStorageLimit` | `scope` (string), `namespace` (string) | `storageLimit` (integer bytes) | `{"storageLimit":50000}` |
| `setNamespaceStorageLimit` | `scope` (string), `namespace` (string), `storageLimit` (integer bytes) | Success or Thunder error type | `{"scope":"DEVICE","namespace":"application","storageLimit":50000}` |

## Performance

The implementation is configured for embedded-device operation with bounded total storage, per-value storage, and per-namespace storage limits. SQLite cache flushing and synchronous database-file synchronization are available on demand.

- Overall storage target: `1000000` bytes by default.
- Maximum value target: `10000` bytes by default.
- Default namespace limit target: `50000` bytes.
- Database busy timeout target: `1000` ms.
- IARM timeout target: `1000` ms.
- Performance tests SHALL measure cache flush success and L1 operation latency where benchmarks are available; no latency or throughput target has been established by existing test code.
- Test coverage SHALL include cache flushing and CRUD operation behavior, while benchmark results and actual throughput goals SHALL be recorded before claiming release performance.

## Security

The configured database path is `/opt/secure/persistent/rdkservicestore` by default, and the plugin declares an optional encryption-key configuration value. Namespace and key validation prevent empty names and values that exceed configured limits.

- Threat: corruption or unauthorized database replacement. Mitigation: integrity checking, backup/recovery, and secure default storage path.
- Threat: resource exhaustion. Mitigation: maximum overall size, maximum value size, and per-namespace limits SHALL reject oversized writes.
- Threat: invalid or missing scope/identifier input. Mitigation: namespace/key validation SHALL return invalid-input-length errors.
- Threat: stale or expired TTL data. Mitigation: TTL reads SHALL require synchronized system time and SHALL reject expired values.
- Security validation SHALL include L1 tests for invalid identifiers and storage limits, plus a database integrity/corruption test suite where the platform supports it.

## Versioning & Compatibility

The plugin configuration includes a legacy database path and initialization migrates legacy database contents when the configured database path differs and the configured database does not already exist. The `getStorageSize` JSON-RPC method is retained as a deprecated compatibility interface while `getStorageSizes` provides the current result shape.

- Plugin implementation version: `1.0` per `PersistentStoreImplementation` service registration.
- Versioning SHALL use semantic versioning (SemVer): `MAJOR.MINOR.PATCH`.
- The current implementation is version `1.0.0`.
- Interface compatibility SHALL preserve the legacy `IStore` methods while forwarding them to device-scoped `IStore2` operations.
- Compatibility SHALL preserve the deprecated `getStorageSize` result shape and add `getStorageSizes` for the current storage-size result.
- Backward compatibility SHALL migrate the configured legacy database path only when the configured database path differs and the configured database does not exist.

## Conformance Testing & Validation

The SQLite backend L1 tests cover input validation, TTL behavior, key and namespace deletion, notifications, cache flushing, namespace and key inspection, storage-size reporting, namespace storage limits, maximum-size enforcement, and limit enforcement.

Validate this specification with:

```bash
openspec validate persistent-store --type spec --strict --json
```

Validate the SQLite implementation with the repository L1 test suite in `plugin/sqlite/l1test/`. Test coverage SHALL include set/get/delete behavior, TTL expiry, notification delivery, cache flushing, namespace/key enumeration, storage-size reporting, and namespace storage-limit enforcement.

Conformance results SHALL be tracked in the CI test report or L1 test output. A pass is valid only when all applicable tests complete successfully; failures SHALL be investigated and reported without changing requirements.

## Covered Code

- plugin/PersistentStore.cpp:
    - PersistentStore::Initialize
    - PersistentStore::Deinitialize
- plugin/PersistentStore.h:
    - PersistentStore::Store2Notification::ValueChanged
    - PersistentStore::RemoteConnectionNotification::Deactivated
- plugin/PersistentStoreJsonRpc.cpp:
    - PersistentStore::RegisterAll
    - PersistentStore::endpoint_setValue
    - PersistentStore::endpoint_getValue
    - PersistentStore::endpoint_deleteKey
    - PersistentStore::endpoint_deleteNamespace
    - PersistentStore::endpoint_getKeys
    - PersistentStore::endpoint_getNamespaces
    - PersistentStore::endpoint_getStorageSize
    - PersistentStore::endpoint_getStorageSizes
    - PersistentStore::endpoint_flushCache
    - PersistentStore::endpoint_getNamespaceStorageLimit
    - PersistentStore::endpoint_setNamespaceStorageLimit
- plugin/PersistentStoreImplementation.cpp:
    - PersistentStoreImplementation::PersistentStoreImplementation
    - PersistentStoreImplementation::~PersistentStoreImplementation
- plugin/PersistentStoreImplementation.h:
    - PersistentStoreImplementation::SetValue
    - PersistentStoreImplementation::GetValue
    - PersistentStoreImplementation::DeleteKey
    - PersistentStoreImplementation::DeleteNamespace
    - PersistentStoreImplementation::FlushCache
    - PersistentStoreImplementation::GetKeys
    - PersistentStoreImplementation::GetNamespaces
    - PersistentStoreImplementation::GetStorageSizes
    - PersistentStoreImplementation::SetNamespaceStorageLimit
    - PersistentStoreImplementation::GetNamespaceStorageLimit
- plugin/sqlite/Store2.h:
    - Sqlite::Store2::TempDirectoryCheck
    - Sqlite::Store2::IntegrityCheck
    - Sqlite::Store2::Backup
    - Sqlite::Store2::Open
    - Sqlite::Store2::SetValue
    - Sqlite::Store2::GetValue
    - Sqlite::Store2::DeleteKey
    - Sqlite::Store2::DeleteNamespace
    - Sqlite::Store2::FlushCache
    - Sqlite::Store2::GetKeys
    - Sqlite::Store2::GetNamespaces
    - Sqlite::Store2::GetStorageSizes
    - Sqlite::Store2::SetNamespaceStorageLimit
    - Sqlite::Store2::GetNamespaceStorageLimit
- plugin/sqlite/l1test/Store2Test.cpp:
    - `AStore2` test cases

## Open Queries

- The CMake and plugin configuration expose `PLUGIN_PERSISTENTSTORE_KEY`, but no SQLite backend code currently references the key. Confirm whether encryption is implemented elsewhere or whether the setting is reserved.
- The implementation accepts account/device scope types in its interface declarations, but the implementation and SQLite backend route scope to `DEVICE`. Confirm whether account-scoped storage is intended and when support will be implemented.
- Architecture documentation mentions periodic backup and transaction batching, but the code read for this specification shows integrity checking and backup operations during backend construction rather than a verified periodic backup mechanism or explicit batching policy.

## References

- [ARCHITECTURE.md](../../../ARCHITECTURE.md)
- [PersistentStore.md](../../../PersistentStore.md)
- [plugin/PersistentStore.config](../../../plugin/PersistentStore.config)
- [plugin/sqlite/l1test/Store2Test.cpp](../../../plugin/sqlite/l1test/Store2Test.cpp)

## Change History

- [2026-12-22] - openspec-templater - Restructured to match spec template.
- [2026-12-22] - openspec-coverage - Expanded interface, performance, security, versioning, and conformance traceability; covered orphaned implementation methods.
