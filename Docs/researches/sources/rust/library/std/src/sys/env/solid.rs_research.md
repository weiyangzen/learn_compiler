# Research: sources/rust/library/std/src/sys/env/solid.rs

## Purpose
Implements SOLID ASP3 environment enumeration and mutation over libc-style environment APIs with explicit locking.

## Important APIs/Data Structures
Defines static `ENV_LOCK: RwLock<()>`, `env_read_lock`, `env`, `getenv`, unsafe `setenv`, unsafe `unsetenv`, and `cvt_env`.

## Control Flow
Enumeration takes a read lock, walks `environ`, parses `key=value`, and returns owned pairs. `getenv` converts the key to a C string, read-locks, calls `libc::getenv`, and clones bytes. Mutation takes a write lock and calls `setenv`/`unsetenv`, mapping `-1` through `cvt_env` to a generic error.

## Dependencies
Depends on SOLID os-string extensions, `libc`, `RwLock`, `PoisonError`, `run_with_cstr`, `memchr`, and common `Env`.

## Integration Points
Selected by `env/mod.rs` for `target_os = "solid_asp3"`. It mirrors Unix environment parsing but has custom error conversion.

## Risks
kmclib may not set errno, so errors lose detail. Correctness depends on all Rust env access using the same lock; external C mutation can still race.

## Test/Build Signals
Build signal is SOLID cfg. Tests should cover parsing, C-string rejection, mutation locks, and generic error mapping.
