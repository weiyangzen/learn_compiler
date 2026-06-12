# Research: sources/rust/src/tools/miri/tests/fail/tail_calls/cc-mismatch.rs

## Purpose
This failing test exercises Miri tail-call validation for calling convention, signature, and return-local lifetime constraints. The file is a failing regression case named `cc-mismatch`, so its observable signal is whether Miri accepts or rejects that scenario under the harness. Key exercised mechanisms include unsafe, extern, and transmute.

## Important APIs/data structures
Declared items: `fn main()`, and `fn f()`. Important exercised APIs/constructs: `unsafe`, `extern`, and `transmute`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `f`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `feature(explicit_tail_calls)`, and `allow(incomplete_features)`. Semantic dependencies include `unsafe`, `extern`, and `transmute`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and rustc/Miri ABI and foreign-item resolution.

## Risks
Tail-call support is unstable and target-specific; ABI checks and diagnostics may change with rustc tail-call lowering. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
