# Research: sources/rust/src/tools/rustfmt/tests/source/try_blocks_heterogeneous.rs

## Purpose
This file is a edition- or style-edition-sensitive formatting fixture; try-block formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `main`, `baz`.
Notable fixture features: feature gates `try_blocks_heterogeneous`; inline rustfmt directives such as `// rustfmt-edition: 2018`; 1 attributes; 3 line(s) over 100 columns; max line length 115.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks generic parameters while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; overflow and wrapping decisions are sensitive to max-width settings; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
49 total line(s), 37 nonblank line(s); source ends with newline; 1 inline rustfmt directive(s); 3 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
