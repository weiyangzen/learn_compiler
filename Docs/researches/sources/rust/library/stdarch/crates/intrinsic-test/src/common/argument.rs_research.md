# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/common/argument.rs

## Purpose

`common/argument.rs` defines the generic argument model and formatting helpers used by both ARM and x86 intrinsic-test generation.

## Important APIs/Data Structures

Important structures are `Argument<T>` and `ArgumentList<T>`. Methods format C and Rust signatures, call parameters, generated value-array names, pass-by-reference decisions, static test inputs, and Rust load statements.

## Control Flow

Argument creation stores position, name, type, and optional immediate constraint. Formatting methods filter constrained immediates out of runtime argument lists, substitute immediate specialization values in calls, pass SIMD and `f16` by reference to C wrappers, and generate deterministic per-argument input arrays and load statements.

## Dependencies

Dependencies are `Constraint`, `Indentation`, `IntrinsicTypeDefinition`, `TypeKind`, `itertools`, and the `PASSES` constant from `gen_rust`.

## Integration Points

This module is central to `gen_c.rs`, `gen_rust.rs`, ARM JSON parsing, and x86 XML parsing because every generated wrapper and test loop uses `ArgumentList` formatting.

## Risks

Risks include stringly generated code, by-reference ABI assumptions for SIMD and `f16`, array-size calculations tied to `PASSES`, and unwrapping immediate values in `as_call_params_c`.

## Test/Build Signals

Build/test signals are generated C and Rust code compiling with matching function signatures and generated loops producing valid loads for scalar and SIMD arguments.
