# Research: sources/rust/src/tools/miri/tests/fail/function_calls/exported_symbol_clashing.rs

## Purpose
This failing test exercises Miri validation around direct calls, extern calls, ABI compatibility, exported symbols, return-place aliasing, unwinding, and target-feature gates. Source comments describe: HELP: it's first defined here, in crate `exported_symbol_clashing`; HELP: then it's defined here again, in crate `exported_symbol_clashing`. The expected diagnostic centers on HELP: it's first defined here, in crate `exported_symbol_clashing`, HELP: then it's defined here again, in crate `exported_symbol_clashing`, and multiple definitions of symbol `foo`. Key exercised mechanisms include unsafe, extern, no_mangle, and export_name.

## Important APIs/data structures
Declared items: `fn foo()`, `fn bar()`, `fn main()`, and `extern fn foo()`. Important exercised APIs/constructs: `unsafe`, `extern`, `no_mangle`, and `export_name`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `foo`, and `bar`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `no_mangle`, and `export_name = "foo"`. Semantic dependencies include `unsafe`, `extern`, `no_mangle`, and `export_name`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and rustc/Miri ABI and foreign-item resolution.

## Risks
Call ABI and exported-symbol behavior is platform-sensitive; expected diagnostics can shift when rustc changes call ABI descriptions, symbol lookup, or unwinding enforcement. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `HELP: it's first defined here, in crate `exported_symbol_clashing``, `HELP: then it's defined here again, in crate `exported_symbol_clashing``, and `ERROR: multiple definitions of symbol `foo``. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
