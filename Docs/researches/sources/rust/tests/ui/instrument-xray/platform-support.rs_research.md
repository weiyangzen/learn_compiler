# Research: sources/rust/tests/ui/instrument-xray/platform-support.rs

## Purpose

`sources/rust/tests/ui/instrument-xray/platform-support.rs` is a passing UI test in the Rust compiler UI suite focused on XRay instrumentation flag validation. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `platform-support.rs`.

## Important APIs and Data Structures

- The file is intentionally small and relies on Rust items, expressions, and inline diagnostics rather than reusable library APIs.

## Control Flow

The file is compiled as a crate root or auxiliary crate; rustc processes attributes, expands macros, builds modules/imports, and then type-checks the reachable items.

## Dependencies

- Dependencies are limited to rustc UI-test infrastructure and the Rust standard/prelude environment implied by the crate edition.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a passing UI test. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/instrument-xray/platform-support.unsupported.stderr`. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the XRay instrumentation flag validation regression signal or invalidate expected diagnostics.

## Test and Build Signals

- Primary signal: compiletest should classify this as a passing UI test and compare any expected diagnostics/output for `sources/rust/tests/ui/instrument-xray/platform-support.rs`.
- Revision matrix: `revisions: unsupported`, `revisions: x86_64-linux`, `revisions: x86_64-darwin`, `revisions: aarch64-darwin`.
