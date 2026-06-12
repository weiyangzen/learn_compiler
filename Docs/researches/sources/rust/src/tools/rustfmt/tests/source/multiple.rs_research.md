# Research: sources/rust/src/tools/rustfmt/tests/source/multiple.rs

## Purpose
This file is a import/use-tree ordering fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `foo`, `baz`, `qux`, `f2`, `f3`, `nodes`, `edges`, `source`, `target`, `main`, `deconstruct`; structs `Foo`, `Bar`; traits `GraphWalk`; modules `doc`, `other`, `a`; macro invocations `hello`, `println`, `Hello`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-normalize_comments: true`, `// rustfmt-wrap_comments: true`, `// rustfmt-format_strings: true`; 17 attributes; trailing whitespace that may be intentional test input; 6 line(s) over 100 columns; max line length 246; 12 doc-comment/doc-attribute occurrence(s).

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks loop/while/for constructs, impl blocks, trait item declarations, macro expansion-shaped token trees, where clauses, generic parameters while preserving source semantics and selected trivia.

## Dependencies
use imports `std::cell::*`, `std::{any, ascii, self, borrow, boxed, char, borrow, boxed, char, borrow, borrow, boxed, char, borrow, boxed, char, borrow, boxed, char, borrow, boxed, char, borrow, boxed, char, borrow, boxed, char, borrow, boxed, char, borrow, boxed, char}`; module declarations `doc`, `other`, `a`.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser. Module declarations make this file relevant to multi-file rustfmt traversal tests.

## Risks
inline rustfmt configuration changes the expected formatter behavior; trailing whitespace may be a deliberate part of the fixture; overflow and wrapping decisions are sensitive to max-width settings; macro bodies may be token trees rather than fully parsed Rust expressions; comment attachment and wrapping can shift item boundaries; module discovery and skip rules can pull in sibling fixture files if invoked as a module tree.

## Test/Build Signals
134 total line(s), 106 nonblank line(s); source ends with newline; 3 inline rustfmt directive(s); 6 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
