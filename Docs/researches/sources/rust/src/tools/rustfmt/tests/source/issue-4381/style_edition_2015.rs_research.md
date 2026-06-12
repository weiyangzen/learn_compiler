# Research: sources/rust/src/tools/rustfmt/tests/source/issue-4381/style_edition_2015.rs

## Purpose
This file is a regression fixture for rustfmt issue 4381; import/use-tree ordering fixture; edition- or style-edition-sensitive formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
no reusable production API; the file is primarily top-level fixture syntax.
Notable fixture features: inline rustfmt directives such as `// rustfmt-style_edition: 2015`.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks top-level item parsing and whitespace normalization while preserving source semantics and selected trivia.

## Dependencies
use imports `std::num::{NonZeroU8, NonZeroU16, NonZeroU32, NonZeroU64}`.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
3 total line(s), 2 nonblank line(s); source ends with newline; 1 inline rustfmt directive(s). Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
