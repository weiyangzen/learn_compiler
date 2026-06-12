# Research: sources/rust/compiler/rustc_codegen_cranelift/src/value_and_place.rs

## Purpose
This file defines the core internal representation of readable values and writable places during Cranelift MIR lowering.

## Important APIs/Data Structures
`CValue` wraps by-reference, scalar, and scalar-pair values with a `TyAndLayout`. `CPlace` wraps local SSA variables, variable pairs, or memory addresses with optional metadata. Helpers include `codegen_field`, lane accessors, `force_stack`, `load_scalar`, `load_scalar_pair`, `write_cvalue`, projections, references/dereferences, and `assert_assignable`.

## Control Flow
Values can stay in SSA form or memory form. Loads inspect backend representation and either load from `Pointer` or reuse SSA values. Writes choose var definitions, scalar stores, scalar-pair stores, or memory copy. Field and lane projections compute offsets using layout data. Unsized fields propagate metadata. Assignment checks recursively compare type shapes to catch backend bugs.

## Dependencies
The file depends on Cranelift variables, values, memory flags, rustc layout/type APIs, `Pointer`, unsize size/alignment logic, and common casting helpers.

## Integration Points
Nearly every lowering path uses `CValue` and `CPlace` to pass operands, locals, return values, projections, refs, derefs, SIMD lanes, and aggregate copies. Debug CLIF comments also rely on their storage descriptions.

## Risks
This is a high-blast-radius file. Incorrect layout offsets, metadata handling, scalar-pair offsets, transmute writes, or assignability assumptions can cause miscompiles. Very large stack slots are fatal. Some operations intentionally bug on unsized by-ref values or unexpected SSA places.

## Test/Build Signals
Aggregate copy tests, fat pointer and DST projection tests, SIMD lane tests, scalar-pair ABI tests, closures/coroutines/ADT generic assignability, and CLIF verifier runs are critical signals.
