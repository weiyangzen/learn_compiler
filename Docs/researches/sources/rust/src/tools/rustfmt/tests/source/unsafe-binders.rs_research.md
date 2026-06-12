# Research: sources/rust/src/tools/rustfmt/tests/source/unsafe-binders.rs

## Purpose
This file is a unsafe syntax formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `foo`, `empty`; structs `Foo`, `Bar`.
Notable fixture features: feature gates `unsafe_binders`; 1 attributes.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks loop/while/for constructs, impl blocks, generic parameters while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
main risk is treating the minimal fixture as production code instead of a formatting regression case.

## Test/Build Signals
16 total line(s), 11 nonblank line(s); source ends with newline. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
