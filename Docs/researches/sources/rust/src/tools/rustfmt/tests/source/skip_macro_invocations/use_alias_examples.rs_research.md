# Research: sources/rust/src/tools/rustfmt/tests/source/skip_macro_invocations/use_alias_examples.rs

## Purpose
This file is a skip_macro_invocations configuration fixture; macro definition or macro invocation formatting fixture; import/use-tree ordering fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
constants/statics `_`; macro invocations `aaa`, `ccc`, `eee`, `fff`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-skip_macro_invocations: ["aaa","ccc"]`.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks macro expansion-shaped token trees while preserving source semantics and selected trivia.

## Dependencies
use imports `crate::{aaa, bbb, ddd}`, `crate::bbb as ccc`, `crate::ddd as eee`.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser. This path participates in skip-macro-invocation option coverage.

## Risks
inline rustfmt configuration changes the expected formatter behavior; macro bodies may be token trees rather than fully parsed Rust expressions; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
32 total line(s), 26 nonblank line(s); source ends with newline; 1 inline rustfmt directive(s). Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
