# Research: sources/rust/src/tools/miri/tests/fail/function_calls/target_feature_wasm.rs

## Purpose
This failing test exercises Miri validation around direct calls, extern calls, ABI compatibility, exported symbols, return-place aliasing, unwinding, and target-feature gates. Source comments describe: Calling functions with `#[target_feature]` is not unsound on WASM, see #84988.; But if the compiler actually uses the target feature, it will lead to an error when the module is loaded.. The expected diagnostic centers on unavailable target features. Key exercised mechanisms include target_feature, and simd.

## Important APIs/data structures
Declared items: `fn main()`, and `fn simd128_fn()`. Important exercised APIs/constructs: `target_feature`, and `simd`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `assert`, `simd128_fn`, and `target_feature`. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `target_feature(enable = "simd128")`. Semantic dependencies include `target_feature`, and `simd`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and target-feature validation in rustc and Miri.

## Risks
Call ABI and exported-symbol behavior is platform-sensitive; expected diagnostics can shift when rustc changes call ABI descriptions, symbol lookup, or unwinding enforcement. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: unavailable target features`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
