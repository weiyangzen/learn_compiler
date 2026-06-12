# Research: sources/rust/src/tools/miri/tests/fail/function_calls/return_pointer_aliasing_write_tail_call.rs

## Purpose
This failing test exercises Miri validation around direct calls, extern calls, ABI compatibility, exported symbols, return-place aliasing, unwinding, and target-feature gates. Source comments describe: This does need an aliasing model and protectors.; We arrange for `myfun` to have a pointer that aliases. The expected diagnostic centers on [stack]^  does not exist in the borrow stack, and [tree]|  /write access .* forbidden/. Key exercised mechanisms include unsafe, intrinsics, ptr, and write.

## Important APIs/data structures
Declared items: `fn main()`, `fn myfun(ptr: *mut i32) -> i32`, and `fn myfun2(ptr: *mut i32) -> i32`. Important exercised APIs/constructs: `unsafe`, `intrinsics`, `ptr`, and `write`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `custom_mir`, `myfun`, `myfun2`, and `write`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::intrinsics::mir::*`. Crate/item attributes include `feature(core_intrinsics)`, `feature(custom_mir)`, `feature(explicit_tail_calls)`, `allow(incomplete_features)`, and `custom_mir(dialect = "runtime", phase = "optimized")`. Semantic dependencies include `unsafe`, `intrinsics`, `ptr`, and `write`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and Rust intrinsic lowering as interpreted by Miri.

## Risks
Call ABI and exported-symbol behavior is platform-sensitive; expected diagnostics can shift when rustc changes call ABI descriptions, symbol lookup, or unwinding enforcement. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `[stack]^ ERROR: does not exist in the borrow stack`, and `[tree]| ERROR: /write access .* forbidden/`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
