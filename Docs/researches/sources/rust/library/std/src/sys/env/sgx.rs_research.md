# Research: sources/rust/library/std/src/sys/env/sgx.rs

## Purpose
Implements Fortanix SGX environment variables as a lazily created global mutex-protected hash map.

## Important APIs/Data Structures
Defines exported static `ENV`, `ENV_INIT`, `EnvStore = Mutex<HashMap<OsString, OsString>>`, helpers `get_env_store`/`create_env_store`, plus `env`, `getenv`, `setenv`, and `unsetenv`.

## Control Flow
`create_env_store` uses `Once` to allocate and publish the map pointer. `env` clones all pairs if the store exists or returns an empty iterator. `getenv` returns none before creation. Mutations create the store if necessary, then update it under lock.

## Dependencies
Depends on `HashMap`, `Mutex`, `Once`, `AtomicUsize`, relaxed atomics, and common `Env`.

## Integration Points
Selected by `env/mod.rs` for Fortanix SGX. Export names ensure one store across std and tests.

## Risks
Uses integer/pointer casts and leaked allocation for static lifetime. There is no host environment import here; values exist only after Rust-side mutation unless initialized elsewhere.

## Test/Build Signals
Build signals include export-name and linkage attributes. Tests should cover empty environment, lazy creation, mutation, and iterator cloning.
