# Research: sources/rust/src/tools/miri/tests/fail/function_calls/target_feature.rs

## Purpose
This failing test exercises Miri validation around direct calls, extern calls, ABI compatibility, exported symbols, return-place aliasing, unwinding, and target-feature gates. The expected diagnostic centers on calling a function that requires unavailable target features: ssse3. Key exercised mechanisms include unsafe, and target_feature.

## Important APIs/data structures
Declared items: `fn main()`, and `fn ssse3_fn()`. Important exercised APIs/constructs: `unsafe`, and `target_feature`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `assert`, `is_x86_feature_detected`, `ssse3_fn`, and `target_feature`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `target_feature(enable = "ssse3")`. Semantic dependencies include `unsafe`, and `target_feature`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and target-feature validation in rustc and Miri.

## Risks
Call ABI and exported-symbol behavior is platform-sensitive; expected diagnostics can shift when rustc changes call ABI descriptions, symbol lookup, or unwinding enforcement. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: calling a function that requires unavailable target features: ssse3`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
