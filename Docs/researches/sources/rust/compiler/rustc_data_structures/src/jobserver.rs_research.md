# Research: sources/rust/compiler/rustc_data_structures/src/jobserver.rs

## Purpose
This module centralizes process-wide jobserver access for rustc and provides a proxy that coordinates compiler worker threads while preserving a token for the process.

## Important APIs/Data Structures
It re-exports `jobserver_crate::{Acquired, Client, HelperThread}`. `initialize_checked` validates or creates the global client, `client` returns the checked client, and `Proxy` tracks `used` and `pending` token counts behind a `parking_lot::Mutex` and `Condvar`.

## Control Flow
`GLOBAL_CLIENT` calls unsafe `Client::from_env_ext(true)` once, falling back to `default_client` for missing/unsupported jobservers and preserving hard errors for malformed environments. `Proxy::new` starts a helper thread that delivers tokens to waiting compiler threads or releases unused tokens. `acquire_thread` either reuses a local unused token or requests one; `release_thread` wakes pending waiters or releases a raw token unless it is the final held token.

## Dependencies
The module depends on `jobserver_crate`, `parking_lot`, `Arc`, `LazyLock`, and `OnceLock`.

## Integration Points
`sync::marker` declares jobserver client/helper types dynamically send/sync. Compiler session startup should call `initialize_checked` before any `client` access.

## Risks
Environment probing is unsafe because Unix file descriptors can be misinterpreted. Access before initialization panics. Token accounting uses `u16`, assuming compiler thread counts stay well below that limit.

## Test/Build Signals
There are no local unit tests in this file; behavior is mainly exercised by compiler parallel build/test runs and jobserver integration.
