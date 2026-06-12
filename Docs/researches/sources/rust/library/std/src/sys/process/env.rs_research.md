# Research: sources/rust/library/std/src/sys/process/env.rs

## Purpose

This file tracks environment modifications requested on `std::process::Command`. It can capture a resolved environment map and expose iterators over pending or resolved variables.

## Important APIs/Data Structures

Important types are `CommandEnv`, `CommandEnvs`, and unstable `CommandResolvedEnvs`. `CommandEnv` stores `clear`, `saw_path`, and a `BTreeMap<EnvKey, Option<OsString>>`.

## Control Flow

`set`, `remove`, and `clear` mutate the pending environment change set. `capture` starts from the current process environment unless cleared, applies additions/removals, and returns a resolved map. `capture_if_changed` avoids allocation for unchanged environments. Iterators expose pending or resolved variables.

## Dependencies

The file depends on `BTreeMap`, `OsStr`, `OsString`, `EnvKey` from the selected process backend, `std::env::vars_os`, and formatting traits.

## Integration Points

Platform process modules embed `CommandEnv` in their `Command` structs and use it when spawning or simulating process execution. `process/mod.rs` re-exports the iterator types.

## Risks

`maybe_saw_path` compares keys to `"PATH"` with platform `EnvKey` semantics, so case behavior must match target environment rules. Capturing the environment reflects the current process at call time, not command construction time.

## Test/Build Signals

Tests should cover set/remove/clear ordering, clearing followed by removal, PATH-change detection, resolved environment iteration, current-env capture, and platform key comparison semantics.
