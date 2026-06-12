# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/tests/proc_macros.rs

## Purpose
This file tests expression completion behavior when source is affected by proc macros. It verifies that completions still work in attribute-expanded bodies and attribute macro inputs, and that certain macro transformations do not expose misleading completion positions.

## Important APIs/data structures
The tests use `expect_test::expect` and `crate::tests::check`. Fixtures declare proc macro fixtures using comments such as `//- proc_macros: identity`, `input_replace`, and `shorten`. Completion expectations include method candidates and expression snippets.

## Control flow
Each test defines a fixture with a macro-annotated item or macro invocation containing `$0`. The harness expands the fixture as configured, computes completions at the mapped source position, and snapshots the resulting list. The final regression cases assert no completions for `shorten!` cases where the marker is inside transformed string/identifier input.

## Dependencies
The file depends on the test fixture proc macro harness, macro expansion and source mapping, method lookup, expression snippet completion, and completion's ability to operate on expanded syntax while reporting results at source positions.

## Integration points
The tests sit at the boundary between proc macro expansion and expression completion. They guard editor behavior for users typing inside items produced by attribute macros or macro inputs that are parsed into expanded Rust code.

## Risks
Proc macro source mapping is fragile: a change can either lose completions in expanded code or create completions at positions that should be opaque. Attribute input replacement may produce valid syntax with a cursor that does not correspond cleanly to user source. Regression tests for issue 13836 specifically protect against completions in inappropriate `shorten!` inputs.

## Test/build signals
Run the `proc_macros` test module under `ide-completion`. Key tests are `complete_dot_in_attr`, `complete_dot_in_attr2`, `complete_dot_in_attr_input`, `complete_dot_in_attr_input2`, `issue_13836_str`, and `issue_13836_ident`.
