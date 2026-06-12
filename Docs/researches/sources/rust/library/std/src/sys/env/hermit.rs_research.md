# Research: sources/rust/library/std/src/sys/env/hermit.rs

## Purpose
Implements Hermit environment storage and mutation using an in-process mutex-protected hash map initialized from a C environment block.

## Important APIs/Data Structures
Defines static `ENV: Mutex<Option<HashMap<OsString, OsString>>>`, `init`, `env`, `getenv`, unsafe `setenv`, and unsafe `unsetenv`.

## Control Flow
`init` locks the map, inserts an empty hash map, walks the null-terminated environment pointer array, parses `key=value` records, and stores them. `env` clones all pairs into `Env`. `getenv`, `setenv`, and `unsetenv` operate under the mutex.

## Dependencies
Depends on `HashMap`, `Mutex`, Hermit `OsStringExt`, `CStr`, `memchr`, and common `Env`.

## Integration Points
Selected by `env/mod.rs` for Hermit. Startup code must call `init` before env access.

## Risks
`env` and `getenv` unwrap the optional store, so missing initialization panics. Parsing intentionally skips malformed records and supports names beginning with `=`.

## Test/Build Signals
Build signal is Hermit cfg. Tests should cover init with null env, malformed entries, mutation, and missing-init behavior.
