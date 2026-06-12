# Research: sources/rust/tests/ui/internal/auxiliary/internal_unstable.rs

## Purpose

`sources/rust/tests/ui/internal/auxiliary/internal_unstable.rs` is a UI test source or auxiliary crate in the Rust compiler UI suite focused on rustc-internal unstable feature gating. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `internal_unstable.rs`.

## Important APIs and Data Structures

- Named types and traits: `Foo`, `Bar`.
- Impl blocks exercise receiver, trait, or coherence resolution for `Foo`.
- Functions and entry points include `unstable`, `method`.
- Local macro definitions include `call_unstable_allow`, `construct_unstable_allow`, `call_method_allow`, `access_field_allow`, `access_field_allow2`, `pass_through_allow`, `call_unstable_noallow`, `construct_unstable_noallow`, `call_method_noallow`, `access_field_noallow`, `pass_through_noallow`, `asm_redirect`.

## Control Flow

The file is compiled as a crate root or auxiliary crate; rustc processes attributes, expands macros, builds modules/imports, and then type-checks the reachable items. Macro expansion is part of the tested path, so generated items/imports must be resolved with the intended hygiene and expansion ordering.

## Dependencies

- It depends on `core` path resolution and lang/prelude availability.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a UI test source or auxiliary crate. Because it is under an `auxiliary` directory, other UI tests can build it first and link or import it via `aux-build` directives. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the rustc-internal unstable feature gating regression signal or invalidate expected diagnostics.
- Macro hygiene and expansion timing can mask regressions if generated spans or names are simplified.

## Test and Build Signals

- Primary signal: compiletest should classify this as a UI test source or auxiliary crate and compare any expected diagnostics/output for `sources/rust/tests/ui/internal/auxiliary/internal_unstable.rs`.
