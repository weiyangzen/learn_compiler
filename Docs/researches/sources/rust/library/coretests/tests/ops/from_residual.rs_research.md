# Research: sources/rust/library/coretests/tests/ops/from_residual.rs

## Purpose
This file is a compile-time regression test that downstream crates can implement `FromResidual<Local>` for `Option`, `ControlFlow`, and `Result`.

## Important APIs/Data Structures
It defines a local marker type `Local` and implements `core::ops::FromResidual<Local>` for `Option<T>`, `ControlFlow<B, C>`, and `Result<T, E>`.

## Control Flow
There are no runtime tests. The implementations use `unimplemented!()` bodies because the important signal is type-checking and coherence acceptance.

## Dependencies
It depends on `core::ops::{ControlFlow, FromResidual}` and compiler trait coherence rules around residual implementations.

## Integration Points
This file is included by `ops.rs` and guards regressions related to the try trait and residual conversions, especially for downstream impl compatibility.

## Risks
Because success is compile-only, the test will not catch runtime behavior bugs. It is sensitive to changes in orphan/coherence rules and core's own `FromResidual` impl shapes.

## Test/Build Signals
If the test crate compiles, the regression is considered covered. Runtime execution should never call the `unimplemented!()` methods.
