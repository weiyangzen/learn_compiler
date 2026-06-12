# Research: sources/rust/src/tools/miri/tests/genmc/fail/simple/2w2w_weak.rs

## Purpose
This failing test exercises Miri GenMC concurrency checking for atomics, weak memory executions, data races, shims, and loom-style interleavings. Source comments describe: The pass tests "2w2w_3sc_1rel.rs", "2w2w_4rel" and "2w2w_4sc" and the fail test "2w2w_weak.rs" are related.; This test has multiple variants using different memory orderings.. The expected diagnostic centers on abnormal termination. Key exercised mechanisms include unsafe, no_mangle, Atomic, Ordering, thread, and abort.

## Important APIs/data structures
Declared items: `fn miri_start(_argc: isize, _argv: *const *const u8) -> isize`, `static/const X`, `static/const Y`, `static/const STORE_ORD_3`, and `static/const STORE_ORD_1`. Important exercised APIs/constructs: `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `thread`, `abort`, `read`, `no_main`, `miri_start`, `genmc`, `assume`, and `store`.

## Control flow
Execution enters `miri_start`, and `#![no_main]` custom entry and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `in`, `executions`, `result`, `orderings`, `between`, `AtomicU64::new`, `not`, and `any`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::sync::atomic::AtomicU64`, `use std::sync::atomic::Ordering::{self, *}`, `use crate::genmc::{join_pthreads, spawn_pthread_closure}`, `path module genmc from ../../../utils/genmc.rs`, and `mod genmc`. Crate/item attributes include `no_main`, `path = "../../../utils/genmc.rs"`, `cfg(seqcst_rel)`, `cfg(acqrel)`, `cfg(not(any(acqrel, seqcst_rel)))`, and `unsafe(no_mangle)`. Semantic dependencies include `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `thread`, `abort`, `read`, and `no_main`.

## Integration points
Miri GenMC test runner and its concurrent execution exploration, inline `//~ ERROR` annotations that bind source locations to diagnostics, and shared Miri test utilities imported by path.

## Risks
GenMC explores concurrent executions; failures can depend on memory ordering, scheduler exploration bounds, and shim modeling for synchronization primitives. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: abnormal termination`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
