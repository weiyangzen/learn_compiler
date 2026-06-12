# Research: sources/rust/tests/ui/imports/underscore-imports/auxiliary/underscore-imports.rs

## Purpose

`sources/rust/tests/ui/imports/underscore-imports/auxiliary/underscore-imports.rs` is a UI test source or auxiliary crate in the Rust compiler UI suite focused on imports and name resolution. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `underscore-imports.rs`.

## Important APIs and Data Structures

- Import/re-export forms under test: `m1::InScope1 as _`, `m2::InScope2 as _`.
- Module declarations: `m1`, `m2`.
- Named types and traits: `InScope1`, `InScope2`.
- Impl blocks exercise receiver, trait, or coherence resolution for `InScope1 for ()`, `InScope2 for ()`.
- Functions and entry points include `in_scope1`, `in_scope2`.
- Local macro definitions include `do_nothing`.

## Control Flow

The file is compiled as a crate root or auxiliary crate; rustc processes attributes, expands macros, builds modules/imports, and then type-checks the reachable items. Macro expansion is part of the tested path, so generated items/imports must be resolved with the intended hygiene and expansion ordering. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted.

## Dependencies

- Dependencies are limited to rustc UI-test infrastructure and the Rust standard/prelude environment implied by the crate edition.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a UI test source or auxiliary crate. Because it is under an `auxiliary` directory, other UI tests can build it first and link or import it via `aux-build` directives. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the imports and name resolution regression signal or invalidate expected diagnostics.
- Import ordering, glob ambiguity, extern-prelude shadowing, and privacy are sensitive to resolver implementation details.
- Macro hygiene and expansion timing can mask regressions if generated spans or names are simplified.

## Test and Build Signals

- Primary signal: compiletest should classify this as a UI test source or auxiliary crate and compare any expected diagnostics/output for `sources/rust/tests/ui/imports/underscore-imports/auxiliary/underscore-imports.rs`.
