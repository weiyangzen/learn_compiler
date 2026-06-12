# Research: sources/rust/compiler/rustc_codegen_cranelift/example/gen_block_iterate.rs

## Purpose

This example checks Rust 2024 generator block iteration and fused iterator behavior under cg_clif.

## Important APIs/Data Structures

Important APIs are `foo() -> impl Iterator<Item = u32>`, `moved() -> impl Iterator<Item = u32>`, `gen` blocks, `yield`, and `Iterator::next` assertions.

## Control Flow

`main` consumes the iterator from `foo`, verifies yielded values and fused `None`, then consumes a `gen move` block that yields once and returns early based on captured state.

## Dependencies

Dependencies include nightly `gen_blocks`, edition 2024, standard library iterators, strings, and generator/coroutine lowering.

## Integration Points

It is part of `BASE_SYSROOT_SUITE` as `aot.gen_block_iterate`, testing AOT lowering of generator state machines.

## Risks

Risks include generator layout bugs, capture/drop handling in `gen move`, incorrect fused behavior, and unstable feature lowering changes.

## Test/Build Signals

Signals are successful compile/run with all `next()` assertions passing; upstream revisions mention next-solver variants, but this local suite compiles the file through its own test runner.
