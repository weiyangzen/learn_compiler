# Research: sources/rust/tests/ui/destructuring-assignment/tuple_struct_destructure_fail.rs

## Purpose
Exercises destructuring assignment diagnostics for tuple structs, variants, and invalid assignment left-hand sides. In-file comments add: Check if `test` is recognized as not a tuple struct but a function call:

## Important APIs/Data Structures
Primary Rust items: `struct TupleStruct`, `enum Enum`, `type Alias`, `trait Test`, `fn test`, `fn main`, `impl Test for Alias<isize>`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks.

## Dependencies
The file integrates directly with the UI test harness through its path, source annotations, and matching expected-output files.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability.

## Test/Build Signals
Expected diagnostic annotations: ERROR=9. Representative annotations: ERROR: `..` can only be used once per tuple struct or variant pattern; ERROR: `..` can only be used once per tuple struct or variant pattern; ERROR: this pattern has 3 fields, but the corresponding tuple struct has 2 fields; ERROR: this pattern has 1 field, but the corresponding tuple struct has 2 fields.
