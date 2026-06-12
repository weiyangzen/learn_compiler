# Research: sources/rust/src/tools/rustfmt/tests/source/structs.rs

## Purpose
This file is a struct declaration or struct literal formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `foo`; structs `Foo`, `S`, `X`, `Writebatch`, `Bar`, `NewType`, `NewInt`, `Qux`, `Tuple`, `Baz`, `State`, `Palette`, and 13 more; modules `m`; macro invocations `deleted`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-normalize_comments: true`, `// rustfmt-wrap_comments: true`; 13 attributes; trailing whitespace that may be intentional test input; 14 line(s) over 100 columns; max line length 133; 5 doc-comment/doc-attribute occurrence(s).

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks loop/while/for constructs, macro expansion-shaped token trees, where clauses, generic parameters while preserving source semantics and selected trivia.

## Dependencies
module declarations `m`.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser. Module declarations make this file relevant to multi-file rustfmt traversal tests.

## Risks
inline rustfmt configuration changes the expected formatter behavior; trailing whitespace may be a deliberate part of the fixture; overflow and wrapping decisions are sensitive to max-width settings; macro bodies may be token trees rather than fully parsed Rust expressions; comment attachment and wrapping can shift item boundaries; module discovery and skip rules can pull in sibling fixture files if invoked as a module tree.

## Test/Build Signals
298 total line(s), 233 nonblank line(s); source ends with newline; 2 inline rustfmt directive(s); 14 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
