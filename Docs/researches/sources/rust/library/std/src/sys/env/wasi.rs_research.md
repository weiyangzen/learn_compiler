# Research: sources/rust/library/std/src/sys/env/wasi.rs

## Purpose
Implements WASI environment access using wasi-libc environment APIs, with optional locking for atomics-enabled targets.

## Important APIs/Data Structures
Declares `__wasilibc_get_environ`, defines `env_read_lock`/`env_write_lock` variants, `env`, `getenv`, unsafe `setenv`, and unsafe `unsetenv`.

## Control Flow
With wasm atomics, reads/writes use an `RwLock`; without atomics, dummy guards are used. `env` calls `__wasilibc_get_environ` lazily, parses null-terminated `key=value` entries, and returns owned pairs. Lookup and mutation use libc `getenv`, `setenv`, and `unsetenv` through C-string helpers.

## Dependencies
Depends on WASI os-string extensions, `libc`, `wasilibc`, `RwLock` under atomics, `run_with_cstr`, `cvt`, and common `Env`.

## Integration Points
Selected by `env/mod.rs` for WASI. It avoids requiring eager environment initialization by using `__wasilibc_get_environ`.

## Risks
Threaded WASI requires locking; single-threaded dummy guards rely on no concurrent mutation. Unsafe vector/pointer parsing depends on wasi-libc environment layout.

## Test/Build Signals
Build signals are WASI cfg and `target_feature = "atomics"`. Tests should cover atomics/non-atomics builds, env enumeration, and mutation.
