# Research: sources/rust/src/tools/miri/tests/fail/function_calls/return_pointer_on_unwind.rs

## Purpose
This failing test exercises Miri validation around direct calls, extern calls, ABI compatibility, exported symbols, return-place aliasing, unwinding, and target-feature gates. Source comments describe: Doesn't need an aliasing model.. The expected diagnostic centers on uninitialized. Key exercised mechanisms include intrinsics, panic, unwind, and repr.

## Important APIs/data structures
Declared items: `fn docall(out: &mut S)`, `fn startpanic() -> ()`, `fn callee() -> S`, `fn main()`, `type S`, and `type alias RET`. Important exercised APIs/constructs: `intrinsics`, `panic`, `unwind`, and `repr`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `repr`, `custom_mir`, `docall`, `callee`, `startpanic`, `panic`, `panic::catch_unwind`, and `unwrap_err`. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::intrinsics::mir::*`, and `use std::panic`. Crate/item attributes include `feature(core_intrinsics)`, `feature(custom_mir)`, `repr(C)`, and `custom_mir(dialect = "runtime", phase = "optimized")`. Semantic dependencies include `intrinsics`, `panic`, `unwind`, and `repr`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and Rust intrinsic lowering as interpreted by Miri.

## Risks
Call ABI and exported-symbol behavior is platform-sensitive; expected diagnostics can shift when rustc changes call ABI descriptions, symbol lookup, or unwinding enforcement. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: uninitialized`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
