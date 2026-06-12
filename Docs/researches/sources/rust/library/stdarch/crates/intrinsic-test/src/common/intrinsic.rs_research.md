# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/common/intrinsic.rs

## Purpose

`common/intrinsic.rs` defines the generic intrinsic model and specialization traversal for immediate arguments.

## Important APIs/Data Structures

The central structure is `Intrinsic<T>`, containing `name`, `arguments`, `results`, and `arch_tags`. The important API is `iter_specializations`, implemented through the recursive helper `recurse_specializations`.

## Control Flow

`iter_specializations` collects argument constraints in declaration order and recursively computes the Cartesian product of their allowed values, calling the provided closure for each immediate tuple. Intrinsics without constraints call the closure once with an empty slice.

## Dependencies

Dependencies are `Constraint`, `ArgumentList`, and `IntrinsicTypeDefinition`.

## Integration Points

Both C and Rust generators use this file to produce one wrapper/binding per immediate specialization, and architecture parsers construct these `Intrinsic` values from metadata.

## Risks

Risks include combinatorial explosion for multiple ranges, recursion depth tied to immediate count, and preserving immediate order so generated Rust and C calls agree.

## Test/Build Signals

Build/test signals are matching generated wrapper names and Rust bindings for every constrained immediate combination.
