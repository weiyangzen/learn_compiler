# Research: sources/rust/tests/ui/instrument-coverage/msvc-link-dead-code-inline-always-85461.rs

## Purpose

`sources/rust/tests/ui/instrument-coverage/msvc-link-dead-code-inline-always-85461.rs` is a passing UI test in the Rust compiler UI suite focused on coverage instrumentation flag validation. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `msvc-link-dead-code-inline-always-85461.rs`.

## Important APIs and Data Structures

- Module declarations: `foo`, `bar`, `baz`.
- Functions and entry points include `called`, `uncalled`, `call_me`.

## Control Flow

The file is compiled as a crate root or auxiliary crate; rustc processes attributes, expands macros, builds modules/imports, and then type-checks the reachable items.

## Dependencies

- Compile flags affect the test: `compile-flags: -Cinstrument-coverage -Ccodegen-units=4 --crate-type dylib -Copt-level=0`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a passing UI test. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the coverage instrumentation flag validation regression signal or invalidate expected diagnostics.

## Test and Build Signals

- Primary signal: compiletest should classify this as a passing UI test and compare any expected diagnostics/output for `sources/rust/tests/ui/instrument-coverage/msvc-link-dead-code-inline-always-85461.rs`.
- Relevant compile flags: `compile-flags: -Cinstrument-coverage -Ccodegen-units=4 --crate-type dylib -Copt-level=0`.
- A successful run/check/build without stderr drift is the expected outcome.
