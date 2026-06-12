# Research: sources/rust-clippy/tests/ui/cfg_attr_rustfmt.rs

## Purpose

This Clippy UI fixture exercises `deprecated_cfg_attr` lint behavior. Active lint configuration in the file targets `clippy::deprecated_cfg_attr` or closely related lint interactions. The source contains 3 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn foo`, `fn skip_on_statements`, `fn main`, `fn f`, `fn msrv_1_29`, `fn msrv_1_30`, `trait Foo`, `mod foo`.
- Crate/item attributes include `#![feature(stmt_expr_attributes)]`, `#![allow(unused, clippy::no_effect, clippy::unnecessary_operation)]`, `#![warn(clippy::deprecated_cfg_attr)]`.

## Control Flow

- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `foo`, `f`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 19: `//~^ deprecated_cfg_attr`; line 24: `//~^ deprecated_cfg_attr`; line 44: `//~^ deprecated_cfg_attr`.

## Dependencies

- Nightly feature gates used: `stmt_expr_attributes`.

## Integration Points

- Located in Clippy UI test tree at `cfg_attr_rustfmt.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::deprecated_cfg_attr`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Configuration-dependent examples can behave differently when compile flags, revisions, or test harness cfgs change.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 3.
- Sample expected markers: line 19: `//~^ deprecated_cfg_attr`; line 24: `//~^ deprecated_cfg_attr`; line 44: `//~^ deprecated_cfg_attr`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

