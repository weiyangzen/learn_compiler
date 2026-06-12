# Research: sources/rust/src/tools/miri/src/shims/tls.rs

## Purpose
This file implements Miri's model for thread-local storage keys, per-thread values, and thread-local destructor execution across pthread-like Unix, macOS, and Windows conventions.

## Important APIs/Data Structures
`TlsKey` is a u128 key. `TlsEntry` stores per-thread scalar data and an optional destructor instance/span. `TlsData` owns key allocation, key maps, and macOS destructor stacks. `TlsDtorsState` is a destructor scheduling state machine with `Init`, `MacOsDtors`, `PthreadDtors`, `WindowsDtors`, and `Done` states. `RunningDtorState` remembers the last pthread key visited.

## Control Flow
Keys are allocated monotonically, with size checks for target key storage. Loads return a null pointer if no value is set. Stores remove entries when the stored value is null. On stack empty, `TlsDtorsState` selects a platform path: macOS first drains `_tlv_atexit` destructors, Unix runs pthread destructors in key order and repeats if destructors set new values, Windows runs callbacks from `.CRT$XLB`, and unsupported targets finish immediately.

## Dependencies
The module depends on rustc layout and span APIs, target OS metadata, link-section lookup, Miri thread IDs, scalar provenance visiting, and root function scheduling.

## Integration Points
Pthread, Windows TLS, and macOS `_tlv_atexit` shims update `TlsData`. The scheduler calls `TlsDtorsState::on_stack_empty` during thread teardown. Provenance GC visits stored TLS values and macOS destructor arguments.

## Risks
Destructor order is deterministic by key order even though POSIX leaves it unspecified. Re-registering destructors can lead to repeated passes. Windows destructor reason is approximated as `DLL_THREAD_DETACH`. Key-space exhaustion is only checked after insertion.

## Test/Build Signals
Tests should cover create/delete/load/store, invalid key UB, null-store removal, per-thread separation, pthread destructor repeat behavior, macOS stack ordering, Windows link-section callbacks, and provenance retention through TLS values.
