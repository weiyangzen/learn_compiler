# Research: sources/rust/tests/ui/recursion/future-stream-buffer-unordered-40003.rs
## Purpose
This file is a recursion, recursion-limit, or recursive-type UI test for `future stream buffer unordered 40003`. It expected to compile and run.

## Important APIs/Data Structures
- declares `main`
- declares `test`
- declares `Future`
- declares `Item`
- declares `Error`
- declares `map`
- declares `flatten_stream`
- declares `IntoFuture`
- declares `into_future`
- declares `Map`
- declares `FlattenStream`
- declares `FutureResult`
- declares `Stream`
- declares `buffer_unordered`

## Control Flow
- The file drives behavior through main function, loops/iteration, closures, macro expansion, recursive type/function shape.
- Primary callable bodies include: `main`, `test`, `map`, `flatten_stream`, `into_future`, `buffer_unordered`, `chunks`, `iter`, `new`.
- The control path deliberately reaches an error, panic, or explicit exit condition to test emitted status/diagnostics.

## Dependencies
- imports `use future::{Future, IntoFuture};`
- imports `use std::result;`
- imports `use crate::{stream, Stream};`
- imports `use crate::IntoFuture;`
- imports `use stream::Stream;`
- attribute `#![allow(unused_must_use)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Recursion-limit and recursive-type tests depend on cycle detection thresholds and overflow reporting.

## Test/Build Signals
- Directive signal: `//@ run-pass`
- Source size: 178 lines; non-comment Rust tokens are present in this listed file only.
