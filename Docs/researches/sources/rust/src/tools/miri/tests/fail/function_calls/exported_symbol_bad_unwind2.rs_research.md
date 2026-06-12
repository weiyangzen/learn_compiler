# Research: sources/rust/src/tools/miri/tests/fail/function_calls/exported_symbol_bad_unwind2.rs

## Purpose
This failing test exercises Miri validation around direct calls, extern calls, ABI compatibility, exported symbols, return-place aliasing, unwinding, and target-feature gates. The expected diagnostic centers on [extern_block]^  unwinding past a stack frame that does not allow unwinding. Key exercised mechanisms include unsafe, extern, no_mangle, panic, abort, and unwind.

## Important APIs/data structures
Declared items: `fn nounwind()`, `fn main()`, and `extern fn nounwind()`. Important exercised APIs/constructs: `unsafe`, `extern`, `no_mangle`, `panic`, `abort`, and `unwind`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `cfg_attr`, `any`, `nounwind`, and `panic`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `feature(rustc_attrs)`, `cfg_attr(any(definition, both), rustc_nounwind)`, `no_mangle`, and `cfg_attr(any(extern_block, both), rustc_nounwind)`. Semantic dependencies include `unsafe`, `extern`, `no_mangle`, `panic`, `abort`, and `unwind`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Call ABI and exported-symbol behavior is platform-sensitive; expected diagnostics can shift when rustc changes call ABI descriptions, symbol lookup, or unwinding enforcement. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `[extern_block]^ ERROR: unwinding past a stack frame that does not allow unwinding`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
