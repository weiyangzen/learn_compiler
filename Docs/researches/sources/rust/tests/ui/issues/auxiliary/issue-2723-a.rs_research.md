# Research: sources/rust/tests/ui/issues/auxiliary/issue-2723-a.rs

## Purpose

`sources/rust/tests/ui/issues/auxiliary/issue-2723-a.rs` is a UI test source or auxiliary crate in the Rust compiler UI suite focused on regression coverage for a historical Rust issue. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `issue-2723-a.rs`.

## Important APIs and Data Structures

- Functions and entry points include `f`, `q`.

## Control Flow

The file is compiled as a crate root or auxiliary crate; rustc processes attributes, expands macros, builds modules/imports, and then type-checks the reachable items.

## Dependencies

- Dependencies are limited to rustc UI-test infrastructure and the Rust standard/prelude environment implied by the crate edition.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a UI test source or auxiliary crate. Because it is under an `auxiliary` directory, other UI tests can build it first and link or import it via `aux-build` directives. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the regression coverage for a historical Rust issue regression signal or invalidate expected diagnostics.
- Unsafe or intrinsic examples may compile while still depending on strict type-size, ABI, stability, or const-eval rules.

## Test and Build Signals

- Primary signal: compiletest should classify this as a UI test source or auxiliary crate and compare any expected diagnostics/output for `sources/rust/tests/ui/issues/auxiliary/issue-2723-a.rs`.
