# Research: sources/rust/src/tools/miri/src/concurrency/genmc/shims.rs

## Purpose
This file implements GenMC-mode shims for operations that Miri intercepts instead of executing as ordinary MIR. It handles failed verifier `assume` statements and selected synchronization primitives, currently system mutex lock, try-lock, and unlock diagnostic items, by forwarding their semantics to the GenMC backend and synchronizing that with Miri's own thread state.

## Important APIs and Data Structures
- `GenmcCtx::handle_assume_block` forwards an assume-block event for the active GenMC thread with an `AssumeType`.
- `get_fn_args` copies and arity-checks intercepted function arguments.
- Private `EvalContextExtPriv` provides helpers for user assume blocking and mutex interception.
- Public `EvalContextExt::genmc_intercept_function` is the dispatch point used by evaluation code to decide whether a function call should be handled by GenMC.
- `EvalContextExt::handle_genmc_verifier_assume` evaluates an assume condition and blocks when it is false.

## Control Flow
Function interception first asserts that the machine is in GenMC mode. It checks the callee's diagnostic item against `sys_mutex_lock`, `sys_mutex_try_lock`, and `sys_mutex_unlock`, extracts the mutex argument, dereferences it, and invokes the corresponding helper. Mutex lock calls may acquire immediately, ask Miri to block and retry after GenMC reschedules the thread, or permanently block if GenMC reports that acquisition cannot proceed in this execution. Try-lock writes a boolean result to the destination and asserts GenMC did not return a reset. Unlock forwards the unlock event to GenMC and returns without mutating the in-memory mutex bytes.

For failed verifier assumes, the current thread is first blocked in GenMC with `AssumeType::User`, then blocked in Miri with `BlockReason::Genmc`; its callback is unreachable because user assumptions should not be unblocked by GenMC.

## Dependencies
The file depends on `genmc_sys::AssumeType`, `GenmcCtx`, `MiriInterpCx`, diagnostic-item lookup via `tcx.is_diagnostic_item`, Miri place and scalar APIs, and thread blocking support from `concurrency::thread`. It also depends on `MAX_ACCESS_SIZE` for asserting that modeled mutex accesses fit GenMC's supported access size.

## Integration Points
The comment in `genmc_intercept_function` states that new intercepted functions must also be added to GenMC scheduling's `get_function_kind`. The helpers integrate with Miri's scheduler by using `BlockReason::Genmc` and callbacks that retry lock acquisition when GenMC reschedules a reset path. The code also coordinates with diagnostics by turning GenMC error strings into UB via `throw_ub_format!`.

## Risks
The shim intentionally keeps mutex state solely in GenMC, so divergence can occur if other code expects meaningful bytes in the mutex object. Several paths still have FIXME comments for better GenMC error handling. Blocking callbacks contain unreachable assumptions, so a GenMC behavioral change that unblocks a permanently blocked mutex or user assume would panic. Size handling uses assertions rather than recoverable diagnostics when a mutex exceeds `MAX_ACCESS_SIZE`.

## Test and Build Signals
Relevant signals are GenMC-enabled Miri tests that exercise mutex lock, try-lock, unlock, failed assumes, and scheduler reset paths. Build coverage must include Linux 64-bit little-endian with the `genmc` feature, since unsupported platforms compile the dummy GenMC module instead. Tests should also validate that diagnostic-item interception remains in sync with GenMC scheduling classification.
