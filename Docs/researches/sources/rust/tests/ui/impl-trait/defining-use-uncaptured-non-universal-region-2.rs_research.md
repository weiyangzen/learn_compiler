# Research: sources/rust/tests/ui/impl-trait/defining-use-uncaptured-non-universal-region-2.rs

## Purpose
issue: #110623. It belongs to the ``impl Trait` behavior` cluster and exercises opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics. The compiletest mode is `check-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of enums `FileSystem`; type aliases `Err`; functions `from_str`, `new_dir`, `insert`, `build`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `4` `impl Trait`-style occurrence(s), `1` range-pattern token occurrence(s), `2` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Macro expansion is part of the flow; notable invocation names include `debug_assert!`.

## Dependencies
- notable `use` paths include `std::{collections::BTreeMap, num::ParseIntError, str::FromStr}`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics.

## Risks
- Compiler changes around opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.
- Range-pattern tests can regress through parser recovery, pattern usefulness, exhaustiveness, or integer/float boundary handling.

## Test and Build Signals
- Compiletest directives present: `//@ check-pass`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `74` line(s), `5` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
