# Research: sources/rust/src/tools/miri/tests/fail/function_calls/check_callback_abi.rs

## Purpose
This failing test exercises Miri validation around direct calls, extern calls, ABI compatibility, exported symbols, return-place aliasing, unwinding, and target-feature gates. Source comments describe: Make sure we check the ABI when Miri itself invokes a function; as part of a shim implementation.. The expected diagnostic centers on calling a function with calling convention "C" using calling convention "Rust". Key exercised mechanisms include unsafe, extern, intrinsics, unwind, transmute, and ptr.

## Important APIs/data structures
Declared items: `fn try_fn(_: *mut u8)`, and `fn main()`. Important exercised APIs/constructs: `unsafe`, `extern`, `intrinsics`, `unwind`, `transmute`, and `ptr`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `try_fn`, `unreachable`, `std::intrinsics::catch_unwind`, and `std::ptr::null_mut`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `feature(core_intrinsics)`. Semantic dependencies include `unsafe`, `extern`, `intrinsics`, `unwind`, `transmute`, and `ptr`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, rustc/Miri ABI and foreign-item resolution, and Rust intrinsic lowering as interpreted by Miri.

## Risks
Call ABI and exported-symbol behavior is platform-sensitive; expected diagnostics can shift when rustc changes call ABI descriptions, symbol lookup, or unwinding enforcement. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: calling a function with calling convention "C" using calling convention "Rust"`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
