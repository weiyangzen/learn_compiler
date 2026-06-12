# Research: sources/rust/src/tools/miri/src/concurrency/genmc/run.rs

## Purpose
This file drives complete GenMC-mode execution. It repeatedly runs the interpreted program under GenMC until estimation or verification finishes, an interpreter error occurs, or GenMC reports an error.

## Important APIs/data structures
`GenmcMode` distinguishes `Estimation` from `Verification`. `run_genmc_mode` is the public entry point, and `run_genmc_mode_impl` contains the repeated-execution loop. Helper methods on `GenmcCtx` print detailed GenMC output, estimation results, and verification summaries.

## Control flow
`run_genmc_mode` first rejects unsupported targets unless they are 64-bit little-endian. If estimation is enabled, it runs the loop once in estimation mode, then runs verification mode. Each loop creates shared GenMC global state, constructs a `GenmcCtx`, repeatedly prepares the next execution, calls `eval_entry`, and then asks GenMC whether to continue, stop, or report an end-of-execution error. On interpreter errors it prints optional GenMC output before returning the error code.

## Dependencies
The file depends on `TyCtxt` for target layout and diagnostics, `MiriConfig`/`GenmcConfig`, `GenmcCtx`, GenMC estimation results, global GenMC state, and `NonZeroI32` process-style error codes.

## Integration points
Miri's top-level execution path calls `run_genmc_mode` when GenMC configuration is present. The supplied `eval_entry` closure performs one concrete program execution using the shared `Rc<GenmcCtx>`.

## Risks
The execution loop is unbounded by Rust code and relies on GenMC eventually returning exploration done or an error. Estimation output divides by explored plus blocked executions, so GenMC must provide meaningful counts. Error reporting has limited source mapping for errors detected only at execution end.

## Test/build signals
GenMC integration tests should verify target rejection, estimation followed by verification, repeated execution until completion, propagation of interpreter failures, and user-facing summary output. Verbose and `print-genmc-output` modes need output-focused coverage.
