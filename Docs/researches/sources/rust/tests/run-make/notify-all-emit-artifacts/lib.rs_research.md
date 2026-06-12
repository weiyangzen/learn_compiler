# Research: sources/rust/tests/run-make/notify-all-emit-artifacts/lib.rs

## Purpose

`sources/rust/tests/run-make/notify-all-emit-artifacts/lib.rs` is a Rust executable fixture used by the `notify-all-emit-artifacts` run-make case, a run-make regression test for notify all emit artifacts. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Functions/entry points: `one`, `two`, `three`, `main`.
- Data/module items: structs none declared directly; enums none declared directly; statics none declared directly; modules `a`, `b`.

## Control Flow

Execution starts in `main`; it either performs a minimal no-op body for link/output validation or calls local/extern functions so the harness can prove the expected dependency was selected and linked.

## Dependencies

- Local same-test siblings include `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `notify-all-emit-artifacts`. It provides a minimal crate body, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- The fixture should compile as an executable when selected by `rmake.rs`; runtime success is meaningful if the harness runs it.
