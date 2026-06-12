# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/struct.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `struct.rs`.
- Source comments describe intent: Everything below this is expected to compile successfully. / We only test matching here as we cannot create non-exhaustive / structs from another crate. i.e. they'll never pass in run-pass tests..

## Important APIs/Data Structures
- Declared items include 2 fns: `fn main`, `fn match_structs`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR cannot create non-exhaustive struct`, `^ ERROR `..` required with struct marked as non-exhaustive`, `^ ERROR cannot initialize a tuple struct which contains private fields [E0423]`, `^ ERROR tuple struct constructor `TupleStruct` is private [E0603]`, `^ ERROR expected value, found struct `UnitStruct` [E0423]`, `... plus 1 more`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Compile-test auxiliary crates: `structs.rs`.
- External crates imported in the test crate: `structs`.
- Rust paths pulled into scope: `structs::{NormalStruct, UnitStruct, TupleStruct, FunctionalRecord}`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `aux-build:structs.rs`.
- Auxiliary build outputs must be available before this test is compiled, tying it to the neighboring auxiliary crate names listed above.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Auxiliary crate coupling means crate names, visibility, and metadata flags must remain consistent across files.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `aux-build:structs.rs`.
- Inline diagnostic annotations: 6 total (6 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 49; non-empty lines: 35.
- Item count by scan: 2; inline diagnostic count: 6; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
