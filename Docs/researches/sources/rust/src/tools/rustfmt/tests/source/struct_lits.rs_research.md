# Research: sources/rust/src/tools/rustfmt/tests/source/struct_lits.rs

## Purpose
This file is a struct declaration or struct literal formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `main`, `matcher`, `issue177`, `issue201`, `issue201_2`, `issue278`, `struct_exprs`, `issue123`, `issue491`, `issue698`, `issue835`, `field_init_shorthand`; structs `Foo`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-normalize_comments: true`, `// rustfmt-wrap_comments: true`; trailing whitespace that may be intentional test input; 7 line(s) over 100 columns; max line length 205.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks closures or closure-like syntax, generic parameters while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; trailing whitespace may be a deliberate part of the fixture; overflow and wrapping decisions are sensitive to max-width settings; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
143 total line(s), 117 nonblank line(s); source ends with newline; 2 inline rustfmt directive(s); 7 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
