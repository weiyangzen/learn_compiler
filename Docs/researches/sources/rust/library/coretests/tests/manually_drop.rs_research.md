# Research: sources/rust/library/coretests/tests/manually_drop.rs

## Purpose
This file tests `core::mem::ManuallyDrop`, including preventing automatic destruction, unsizing boxed manually dropped slices, clone/clone_from behavior, and explicit const dropping.

## Important APIs/Data Structures
The tests use `ManuallyDrop`, `ManuallyDrop::new`, unsafe `ManuallyDrop::drop`, `Box<ManuallyDrop<[T]>>`, `Clone`/`clone_from`, `core::cell::Cell`, local `Drop` implementations, and const `Drop` support.

## Control Flow
The smoke test wraps a type whose normal drop would panic, drops the `ManuallyDrop` wrapper without dropping the inner value, drops a boxed unsized manually dropped slice, and exercises clone/clone_from without dropping protected contents. The const test creates three manually dropped values and explicitly drops each one, validating that the const counter reaches three.

## Dependencies
The file depends on `core::mem::ManuallyDrop`, `core::cell::Cell`, and crate-level const destruction features.

## Integration Points
It is included by the crate root as `mod manually_drop;` and protects low-level ownership control used by unsafe abstractions.

## Risks
Risks include accidental automatic drops, clone/clone_from dropping protected contents, broken unsizing for boxed `ManuallyDrop<[T]>`, incorrect explicit const drop behavior, and changes to `ManuallyDrop` layout or semantics.

## Test/Build Signals
Passing tests indicate `ManuallyDrop` continues to suppress implicit destruction while explicit `ManuallyDrop::drop` works in const code.
