# Research: sources/rust/src/tools/rustfmt/tests/source/issue-5270/merge_derives_true.rs

## Purpose
This file is a regression fixture for rustfmt issue 5270. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
structs `DoNotMergeDerives`, `DoNotMergeDerivesSkipInMiddle`, `DoNotMergeDerivesSkipAtEnd`, `MergeDerives`; modules `inner_attribute_derive_skip`, `outer_attribute_derive_skip`, `no_derive_skip`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-merge_derives:true`; 26 attributes.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks top-level item parsing and whitespace normalization while preserving source semantics and selected trivia.

## Dependencies
module declarations `inner_attribute_derive_skip`, `outer_attribute_derive_skip`, `no_derive_skip`.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser. Module declarations make this file relevant to multi-file rustfmt traversal tests.

## Risks
inline rustfmt configuration changes the expected formatter behavior; comment attachment and wrapping can shift item boundaries; module discovery and skip rules can pull in sibling fixture files if invoked as a module tree.

## Test/Build Signals
62 total line(s), 54 nonblank line(s); source ends with newline; 1 inline rustfmt directive(s). Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
