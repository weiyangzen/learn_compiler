# Research: sources/rust/tests/ui/impl-trait/example-calendar.rs

## Purpose
! Derived from: <https://raw.githubusercontent.com/quickfur/dcal/master/dcal.d>. ! ! Originally converted to Rust by [Daniel Keep](https://github.com/DanielKeep). It belongs to the ``impl Trait` behavior` cluster and exercises opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics. The compiletest mode is `run-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of macros `assert_eq_cal!`; traits `IteratorExt`, `DateIterator`, `PasteBlocks`, `Chunks`; structs `NaiveDate`, `GroupBy`, `InGroup`, `PasteBlocksIter`, `ChunksIter`; enums `Weekday`; type aliases `Output`, `Item`; constants/statics `COLS_PER_DAY`, `COLS_PER_WEEK`, `MONTH_NAMES`, `COL_SPACING`, `MONTHS_PER_ROW`; functions `from_ymd`, `year`, `month`, `day`, `succ`, `weekday`, `isoweekdate`, `first_week_in_prev_year`, `year_first_day_of_week`, `weeks_in_year`, `last_week_number`, `day_of_year`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `20` `impl Trait`-style occurrence(s), `17` range-pattern token occurrence(s), `4` `match` expression(s), `35` assertion macro call(s), and `30` closure literal(s).
- Crate/item attributes steer the test through `#![feature(step_trait,`, `#[derive(Copy, Clone, Debug, Eq, Ord, PartialEq, PartialOrd)]`, `#[derive(Copy, Clone, Debug, Eq, Ord, PartialEq, PartialOrd)]`, `#[derive(Copy, Clone)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Macro expansion is part of the flow; notable invocation names include `unreachable!`, `write!`, `vec!`, `assert_eq_cal!`.
- Runtime assertions or const-evaluable assertions provide `35` direct behavioral check(s).

## Dependencies
- notable `use` paths include `std::fmt::Write`, `Weekday::*`
- unstable feature gates: `step_trait,
           unboxed_closures,`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics.

## Risks
- Compiler changes around opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.
- Range-pattern tests can regress through parser recovery, pattern usefulness, exhaustiveness, or integer/float boundary handling.

## Test and Build Signals
- Compiletest directives present: `//@ run-pass`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `839` line(s), `50` function(s), `4` trait(s), `0` impl block(s), and `1` macro definition(s).
