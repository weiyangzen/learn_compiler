# Research: sources/rust/compiler/rustc_codegen_cranelift/src/concurrency_limiter.rs

## Purpose
This module limits concurrent backend jobs using rustc's jobserver. It coordinates worker progress with acquired tokens, tracks pending/active jobs, and reports jobserver acquisition errors as fatal diagnostics.

## Important APIs and Data Structures
- `ConcurrencyLimiter::new` creates shared state, a condition variable, and a jobserver helper thread.
- `ConcurrencyLimiter::acquire` blocks until a token is available and returns a `ConcurrencyLimiterToken`.
- `ConcurrencyLimiter::finished` asserts all jobs are done and suppresses the drop panic.
- `ConcurrencyLimiterToken` releases a job slot on drop.
- `state::ConcurrencyLimiterState` tracks `pending_jobs`, `active_jobs`, poisoning state, stored errors, and available tokens.

## Control Flow
The limiter starts with one implicit token. The helper thread receives acquired jobserver tokens and appends them to shared state, or poisons the state on acquisition failure. `acquire` loops under the mutex, starts a job if an existing token is free, otherwise requests another token and waits on the condition variable. Token drop decrements pending and active jobs, then wakes another waiter. `finished` consumes the helper thread and verifies no jobs remain.

## Dependencies
The module depends on `Arc`, `Mutex`, `Condvar`, rustc's `jobserver::HelperThread`, and `DiagCtxtHandle` for fatal diagnostics.

## Integration Points
The backend's parallel compilation scheduler should wrap each worker task with an acquired token and call `finished` when all scheduled work completes. The limiter does not itself spawn codegen jobs; it gates them.

## Risks
The file explicitly notes worker panics are not gracefully handled. Forgetting `finished` causes a drop panic. Poisoned jobserver state must drop the mutex before fatal diagnostics to avoid mutex poisoning side effects. State invariants assume every acquired token object is dropped exactly once.

## Test/Build Signals
Stress builds with many codegen units, constrained jobserver tokens, and induced helper-thread errors are useful. Deadlocks, assertion failures in state invariants, or the "Forgot to call finished()" panic signal misuse.
