# Research: sources/rust/tests/ui/layout/aggregate-lang/struct-offsets.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. The file comment notes: order is `begin, end`

## Important APIs/Data Structures
Top-level declarations include struct `Overaligned`, struct `ReprRustStruct`, fn `test_fields_make_sense`, fn `test_non_overlapping`, fn `test_fields_non_overlapping`, fn `test_fields_aligned`, fn `main`. Representation attributes present: `repr(align(64))`. Relevant crate/item attributes include `repr(align(64))`, `allow(dead_code)`, `allow(dead_code)`. Macro definitions or invocations are part of the public test surface for expansion or parsing.

Key declared items:
- `struct Overaligned`
- `struct ReprRustStruct`
- `fn test_fields_make_sense`
- `fn test_non_overlapping`
- `fn test_fields_non_overlapping`
- `fn test_fields_aligned`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation.

## Dependencies
- `core::mem`
- `size_of`
- `align_of`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
