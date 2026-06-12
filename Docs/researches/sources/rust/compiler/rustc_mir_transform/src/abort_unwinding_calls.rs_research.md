# Research: sources/rust/compiler/rustc_mir_transform/src/abort_unwinding_calls.rs

## Purpose
This MIR pass enforces panic-abort and ABI unwind guarantees by rewriting unwind behavior in function bodies. It ensures that foreign or otherwise unwind-capable calls cannot unwind through Rust-defined functions whose ABI does not permit unwinding, and removes cleanup edges where the target cannot represent unwinding.

## Important APIs/data structures
The pass is `AbortUnwindingCalls`, implementing `crate::MirPass`. It inspects `Body`, `BasicBlockData`, and `TerminatorKind` values and mutates `UnwindAction`s. It uses `layout::fn_can_unwind` to classify the current body and callees, `ExternAbi` to interpret ABI behavior, `PanicStrategy` and target feature checks to model whether unwinding exists at the target ABI level, and `UnwindTerminateReason::Abi` for ABI-forbidden unwinds.

## Control flow
`run_pass` returns early for non-function-like bodies to avoid cyclic queries through `tcx.type_of`. It computes whether the compilation target supports unwinding at all, then determines whether the current function body may unwind. It walks all terminators, rewriting `UnwindResume` to `Unreachable` on targets without unwinding or to `UnwindTerminate(Abi)` in nounwind bodies. For non-cleanup blocks it classifies call, drop, assert, false-unwind, and inline-asm terminators, then either removes unwind edges as unreachable or replaces `Continue` unwinds with ABI termination. Finally it removes newly-dead blocks.

## Dependencies
The pass depends on rustc middle MIR types, type context queries, ABI/layout unwind classification, AST inline assembly unwind flags, session panic strategy, and `super::simplify::remove_dead_blocks`.

## Integration points
It is a required MIR pass and is also invoked explicitly from coroutine resume/drop body generation to repair unwind edges after state-machine construction. It interacts with later codegen assumptions that Rust functions are nounwind under `panic=abort`, and with WebAssembly configurations where exception handling may be unavailable.

## Risks
Incorrect `fn_can_unwind` classification can either leave UB-capable unwind paths in nounwind bodies or over-prune valid cleanup. The wasm exception-handling feature gate is target-sensitive, so stale feature assumptions could produce invalid exception-related instructions. Cleanup blocks are deliberately skipped for call-site rewriting, so correctness relies on `UnwindResume` rewriting and dead-block cleanup to handle the cleanup path.

## Test/build signals
Useful signals include MIR validation after required passes, panic-abort tests involving `extern "C-unwind"` calls, inline assembly with `MAY_UNWIND`, drops under `panic_in_drop`, and wasm panic-abort builds with and without exception handling. The final dead-block removal should leave no stale cleanup edges to unreachable landing pads.
