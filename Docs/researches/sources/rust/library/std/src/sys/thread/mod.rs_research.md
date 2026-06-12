# Research: sources/rust/library/std/src/sys/thread/mod.rs

## Purpose
`thread/mod.rs` selects the platform-specific thread backend for Rust `std` and supplies a generic `sleep_until` fallback for targets without a specialized absolute sleep.

## Important APIs/Data Structures
- `cfg_select!` chooses backends including Hermit, Motor, SGX, SOLID, TeeOS, UEFI, Unix/WASI, VexOS, wasm atomics, Windows, Xous, or unsupported.
- Re-exports backend `Thread`, `sleep`, `yield_now`, `available_parallelism`, `current_os_id`, `set_name`, and `DEFAULT_MIN_STACK_SIZE` as applicable.
- Generic `sleep_until(deadline)` loops on `Instant::now()` and `sleep(delay)`.

## Control Flow
Compile-time cfgs choose a backend and fill unsupported functions from `unsupported.rs` where a target lacks capabilities. The fallback `sleep_until` repeatedly computes remaining time and sleeps until the deadline has passed, guarding against clock mismatches that could cause early return.

## Dependencies
- Sibling thread backend files.
- Target cfgs for OS, vendor, environment, family, and features.
- `crate::time::Instant` for fallback `sleep_until`.

## Integration Points
- Public `std::thread` APIs depend on this module for spawning, joining, naming, sleeping, yielding, and parallelism.
- Synchronization and parking code may call thread identity or yielding APIs.

## Risks
- Re-export mismatches can silently route a target to unsupported stubs.
- Fallback `sleep_until` can oversleep and relies on `sleep` not returning before the requested duration in a way that loops forever.
- SGX intentionally uses unsupported `set_name` to avoid leaking enclave data.

## Test/Build Signals
- Cross-target builds should confirm each cfg arm's export set.
- Sleep-until tests should verify no early return on targets using the fallback.
