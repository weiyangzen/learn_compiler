# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/common/gen_c.rs

## Purpose

`common/gen_c.rs` writes C wrapper source files for generated intrinsic comparison tests.

## Important APIs/Data Structures

The main API is `write_wrapper_c`, parameterized by `IntrinsicTypeDefinition`. It emits notice text, standard headers, platform headers, and one wrapper function per intrinsic specialization.

## Control Flow

For each intrinsic, `iter_specializations` enumerates immediate values, and the generator writes a C function that takes a destination pointer plus non-immediate arguments, calls the target intrinsic with immediate literals and runtime arguments, and stores the result through `__dst`.

## Dependencies

Dependencies are `Intrinsic`, `IntrinsicTypeDefinition`, `ArgumentList` formatting methods, and `itertools` for specialization suffix formatting.

## Integration Points

It is called by `SupportedArchitectureTest::generate_c_file` to produce `c_programs/wrapper_N.c` chunks that generated Rust crates link through `cc`.

## Risks

Risks include generated C signature mismatches, unsupported void-return intrinsics, immediate suffix collisions, and platform headers not declaring a requested intrinsic.

## Test/Build Signals

Build signals are successful C compilation by each generated crate's `build.rs` and matching wrapper symbols found by Rust FFI bindings.
