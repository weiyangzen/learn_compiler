# Research: sources/rust/src/tools/rustfmt/tests/source/issue_3853.rs

## Purpose
This file is a regression fixture for rustfmt issue 3853; indentation style fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `by_ref_with_block_before_ident`, `mut_block_before_ident`, `ref_and_mut_blocks_before_ident`, `sub_pattern`, `no_prefix_block_before_ident`, `issue_3853`, `double_slash_comment_between_lhs_and_rhs`, `block_comment_between_lhs_and_rhs`; macro invocations `println`.
Notable fixture features: literal tab indentation.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks macro expansion-shaped token trees while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
tab width and hard-tab settings can affect indentation comparisons; macro bodies may be token trees rather than fully parsed Rust expressions; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
52 total line(s), 45 nonblank line(s); source ends with newline; tab bytes detected. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
