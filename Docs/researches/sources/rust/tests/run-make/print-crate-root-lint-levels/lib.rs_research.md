# Research: sources/rust/tests/run-make/print-crate-root-lint-levels/lib.rs

## Purpose

`sources/rust/tests/run-make/print-crate-root-lint-levels/lib.rs` is a Rust source fixture used by the `print-crate-root-lint-levels` run-make case, a run-make regression test for print crate root lint levels. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `allow(unexpected_cfgs)`, `expect(unused_mut)`.
- Data/module items: structs none declared directly; enums none declared directly; statics none declared directly; modules `my_mod`.

## Control Flow

The source has no meaningful runtime flow; its compile-time attributes, crate name, or empty body are the behavior under test.

## Dependencies

- Local same-test siblings include `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `print-crate-root-lint-levels`. It provides a minimal crate body, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- Successful compilation and expected crate resolution are the main signals.
