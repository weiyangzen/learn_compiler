# Research: sources/rust/src/tools/rustfmt/tests/source/item-brace-style-always-next-line.rs

## Purpose
This file is a rustfmt source regression fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `function`; structs `B`, `D`; enums `A`, `C`; traits `Trait`, `Trait2`, `Trait3`; modules `M`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-brace_style: AlwaysNextLine`.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks loop/while/for constructs, impl blocks, trait item declarations, where clauses, generic parameters while preserving source semantics and selected trivia.

## Dependencies
module declarations `M`.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser. Module declarations make this file relevant to multi-file rustfmt traversal tests.

## Risks
inline rustfmt configuration changes the expected formatter behavior; comment attachment and wrapping can shift item boundaries; module discovery and skip rules can pull in sibling fixture files if invoked as a module tree.

## Test/Build Signals
64 total line(s), 47 nonblank line(s); source ends with newline; 1 inline rustfmt directive(s). Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
