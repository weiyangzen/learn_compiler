# Research: sources/rust/library/std/src/sys/env/unsupported.rs

## Purpose
Provides unsupported-target environment behavior.

## Important APIs/Data Structures
Defines uninhabited `Env(!)`, `Debug`, `Iterator`, `env`, `getenv`, unsafe `setenv`, and unsafe `unsetenv`.

## Control Flow
`env()` panics as unsupported. `getenv` always returns `None`. `setenv` and `unsetenv` return `io::ErrorKind::Unsupported` errors.

## Dependencies
Depends on `OsStr`, `OsString`, `fmt`, and `io`.

## Integration Points
Used by `env/mod.rs` fallback and re-used by zkVM for `env`, `setenv`, and `unsetenv` while zkVM supplies custom `getenv`.

## Risks
Calling `env()` is a hard panic, unlike args fallback which is empty. This is intentional but important for higher-level API behavior.

## Test/Build Signals
Tests should assert unsupported errors and `getenv` none. Build signal is fallback cfg selection.
