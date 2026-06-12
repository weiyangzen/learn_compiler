# Research: sources/rust/library/test/src/term/terminfo/parser/compiled/tests.rs

## Purpose
Tests consistency of compiled terminfo capability-name tables.

## Important APIs/data structures
Uses `boolfnames`, `boolnames`, `numfnames`, `numnames`, `stringfnames`, and `stringnames` from the parser module.

## Control flow
`test_veclens` asserts paired long-name and short-name arrays have equal lengths for booleans, numbers, and strings.

## Dependencies
Depends on the parent `compiled.rs` module.

## Integration points
Protects parser indexing in `parse`, which assumes the paired tables align by capability index.

## Risks
A length-only check cannot catch wrong ordering or incorrect names, but it prevents immediate out-of-bounds mismatches after table edits.

## Test/build signals
Passing this test indicates the parser's capability table pairs remain structurally aligned.
