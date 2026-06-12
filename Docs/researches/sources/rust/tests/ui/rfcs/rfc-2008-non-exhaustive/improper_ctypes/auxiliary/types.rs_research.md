# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/improper_ctypes/auxiliary/types.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is serves as a compile-test regression case, using a compact crate to pin compiler behavior for `types.rs`.
- Source comments describe intent: Note the absence of repr(C): it's not necessary, and recent C code can now use repr hints too..

## Important APIs/Data Structures
- Declared items include 3 enums, 4 structs: `enum NonExhaustiveEnum`, `struct NormalStruct`, `struct UnitStruct`, `struct TupleStruct`, `enum NonExhaustiveVariants`, `enum NonExhaustiveCLikeEnum`, `struct NormalStructWithNonExhaustiveCLikeEnum`.
- Notable crate/item attributes: `#[non_exhaustive]`, `#[repr(C)]`, `#[non_exhaustive] Unit,`, `#[non_exhaustive] Tuple(u32),`, `#[non_exhaustive] Struct { field: u32 }`, `#[repr(u32)]`.

## Control Flow
- Control flow is mostly declarative: item definitions, constants, attributes, or patterns are enough for the compiler pass under test to run.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.
- Because it lives under an `auxiliary` directory, this crate is intended to be built by neighboring UI tests through `aux-build` directives rather than being the primary diagnostic test.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.

## Risks
- Auxiliary crate coupling means crate names, visibility, and metadata flags must remain consistent across files.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 46; non-empty lines: 40.
- Item count by scan: 7; inline diagnostic count: 0; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
