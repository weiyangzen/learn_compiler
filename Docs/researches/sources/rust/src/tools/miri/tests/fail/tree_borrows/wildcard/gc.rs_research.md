# Research: sources/rust/src/tools/miri/tests/fail/tree_borrows/wildcard/gc.rs

## Purpose
This failing test exercises Tree Borrows diagnostics for protected accesses, wildcard/exposed pointer behavior, frozen and conflicted states, and implicit write handling. Source comments describe: / Checks that the garbage collector doesn't remove any exposed tags.; If y wasn't exposed, this would gc it.. The expected diagnostic centers on /read access through <wildcard> at .* is forbidden/. Key exercised mechanisms include unsafe, and read.

## Important APIs/data structures
Declared items: `fn main()`. Important exercised APIs/constructs: `unsafe`, and `read`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `utils::run_provenance_gc`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `path module utils from ../../../utils/mod.rs`, and `mod utils`. Crate/item attributes include `path = "../../../utils/mod.rs"`. Semantic dependencies include `unsafe`, and `read`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and shared Miri test utilities imported by path.

## Risks
Tree Borrows is model-specific and stateful; small retag, exposure, or protector changes can change which access is reported first. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: /read access through <wildcard> at .* is forbidden/`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
