# Research: sources/rust/tests/ui/internal/internal-unstable-asm-experimental-arch.rs

## Purpose

`sources/rust/tests/ui/internal/internal-unstable-asm-experimental-arch.rs` is a passing UI test in the Rust compiler UI suite focused on rustc-internal unstable feature gating. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `internal-unstable-asm-experimental-arch.rs`.

## Important APIs and Data Structures

- External crate entries: `internal_unstable`.

## Control Flow

The file is compiled as a crate root or auxiliary crate; rustc processes attributes, expands macros, builds modules/imports, and then type-checks the reachable items. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted.

## Dependencies

- Auxiliary crates declared by directives: `aux-build:internal_unstable.rs`.
- The source names external crates or built-in crates such as `internal_unstable`.
- Compile flags affect the test: `compile-flags: --crate-type=lib`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a passing UI test. The crate builds against auxiliary test crates before the primary compile step. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the rustc-internal unstable feature gating regression signal or invalidate expected diagnostics.

## Test and Build Signals

- Primary signal: compiletest should classify this as a passing UI test and compare any expected diagnostics/output for `sources/rust/tests/ui/internal/internal-unstable-asm-experimental-arch.rs`.
- Relevant compile flags: `compile-flags: --crate-type=lib`.
- Auxiliary build prerequisites: `aux-build:internal_unstable.rs`.
- A successful run/check/build without stderr drift is the expected outcome.
