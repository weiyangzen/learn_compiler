# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-api/src/pool.rs

## Purpose

Implements a small pool of proc-macro server processes so rust-analyzer can load proc-macro dylibs into multiple workers and route expansion requests to the least busy live worker.

## Important APIs and Data Structures

The central type is `ProcMacroServerPool`, which stores an `Arc<[ProcMacroServerProcess]>` and a shared protocol version. Important methods are `new`, `exited`, `pick_process`, `load_dylib`, and `version`.

## Control Flow

Pool construction captures the version from the first worker. `load_dylib` asks the first worker for the macro list, loads the same dylib into the remaining workers in parallel with rayon, records the dylib modified time, and returns `ProcMacro` handles tied back to the pool. `pick_process` skips exited workers and returns an idle worker immediately or the lowest active request count.

## Dependencies

Depends on `rayon` for parallel worker initialization and on `MacroDylib`, `ProcMacro`, `ServerError`, and `ProcMacroServerProcess` from this crate. It also reads filesystem metadata to track dylib modification time for equality and reload decisions upstream.

## Integration Points

This pool sits between `ProcMacroClient` and individual `ProcMacroServerProcess` instances. It ensures every worker has loaded a dylib before expansions are distributed, which matters because proc-macro expansion calls are per-process and server-side dylib state is cached.

## Risks

`new` assumes at least one worker. `exited` only reports an error when all workers have exited, so partial worker loss is tolerated but can reduce capacity. Dylib loading fans out after the first successful list call; failures on any remaining worker abort the whole load.

## Test and Build Signals

Test coverage is indirect through client/server expansion tests and multi-process client use. Build signals are rayon availability and compile-time agreement with private fields of `ProcMacro` in `lib.rs`.
