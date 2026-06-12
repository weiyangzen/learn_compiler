# Research: sources/rust/src/tools/rustfmt/tests/source/issue-3585/reorder_imports_disabled.rs

## Purpose
This file is a regression fixture for rustfmt issue 3585; import/use-tree ordering fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
no reusable production API; the file is primarily top-level fixture syntax.
Notable fixture features: inline rustfmt directives such as `// rustfmt-inline_attribute_width: 100`, `// rustfmt-reorder_imports: false`; 4 attributes.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks top-level item parsing and whitespace normalization while preserving source semantics and selected trivia.

## Dependencies
use imports `crateb`, `cratea`; extern crates `crateb`, `cratea`.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
12 total line(s), 10 nonblank line(s); source ends with newline; 2 inline rustfmt directive(s). Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
