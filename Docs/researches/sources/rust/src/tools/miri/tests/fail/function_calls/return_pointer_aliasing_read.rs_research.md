# Research: sources/rust/src/tools/miri/tests/fail/function_calls/return_pointer_aliasing_read.rs

## Purpose
This failing test exercises Miri validation around direct calls, extern calls, ABI compatibility, exported symbols, return-place aliasing, unwinding, and target-feature gates. Source comments describe: We arrange for `myfun` to have a pointer that aliases; its return place. Even just reading from that pointer is UB.. The expected diagnostic centers on [stack]^  does not exist in the borrow stack, [tree]|  /read access .* forbidden/, and [none]|  uninitialized. Key exercised mechanisms include unsafe, intrinsics, ptr, and read.

## Important APIs/data structures
Declared items: `fn main()`, and `fn myfun(ptr: *mut i32) -> i32`. Important exercised APIs/constructs: `unsafe`, `intrinsics`, `ptr`, and `read`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `custom_mir`, `myfun`, and `read`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::intrinsics::mir::*`. Crate/item attributes include `feature(core_intrinsics)`, `feature(custom_mir)`, and `custom_mir(dialect = "runtime", phase = "optimized")`. Semantic dependencies include `unsafe`, `intrinsics`, `ptr`, and `read`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and Rust intrinsic lowering as interpreted by Miri.

## Risks
Call ABI and exported-symbol behavior is platform-sensitive; expected diagnostics can shift when rustc changes call ABI descriptions, symbol lookup, or unwinding enforcement. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `[stack]^ ERROR: does not exist in the borrow stack`, `[tree]| ERROR: /read access .* forbidden/`, and `[none]| ERROR: uninitialized`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
