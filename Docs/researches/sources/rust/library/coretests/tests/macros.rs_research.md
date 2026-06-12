# Research: sources/rust/library/coretests/tests/macros.rs

## Purpose
This file tests standard and core macros including assertions, matches-style macros, `cfg_select!`, and temporary scope behavior introduced by macro expansion.

## Important APIs/Data Structures
The tests use `assert_eq!`, `assert_ne!`, `assert!`, `matches!`, `assert_matches!`, `debug_assert_matches!`, `cfg_select!`, cfg attributes, local traits/structs, and a `MutRefWithDrop` helper that mutates through a dropped reference.

## Control Flow
Assertion tests verify accepted syntax such as trailing commas, escaping, and leading pattern pipes. `cfg_select!` tests compile different branches based on target cfgs and debug assertions. Later compile-only functions validate expression and wildcard acceptance. The temporary-scope test observes drop timing.

## Dependencies
The file depends on std macro exports, core option aliases in cfg branches, target cfg values, and drop semantics.

## Integration Points
It is included by the crate root as `mod macros;` and protects macro parsing/expansion behavior visible to all Rust users.

## Risks
Risks include macro grammar regressions, cfg branch duplication, debug/release cfg mismatches, lint interaction changes, and temporary lifetime changes from macro expansion.

## Test/Build Signals
Passing tests show that macro syntax, cfg selection, and expansion-time scope behavior remain compatible.
