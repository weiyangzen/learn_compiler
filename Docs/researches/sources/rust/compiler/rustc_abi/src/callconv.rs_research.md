# Research: sources/rust/compiler/rustc_abi/src/callconv.rs

## Purpose
`callconv.rs` implements homogeneous aggregate detection for type layouts. This identifies aggregate values whose leaf fields are all passed through the same register class, a property used by target ABI lowering.

## Important APIs/Data Structures
The file exports `HomogeneousAggregate`, `Heterogeneous`, and re-exports `Reg` and `RegKind` from `callconv/reg.rs`. Under the `nightly` feature it implements `TyAndLayout::homogeneous_aggregate`, operating over `BackendRepr`, `FieldsShape`, `Variants`, and `TyAbiInterface`.

## Control Flow
Scalar layouts map integers and pointers to integer registers and floats to float registers. SIMD fixed vectors map to vector registers, while scalable vectors are unreachable for this query. Aggregate layouts recurse through arrays, unions, arbitrary fields, and enum variants, ignoring 1-ZST fields, rejecting padding gaps for non-unions, merging compatible register units, and rejecting layouts whose data does not exactly cover the full size.

## Dependencies
The algorithm depends on layout abstractions from `rustc_abi`: `BackendRepr`, `FieldsShape`, `Primitive`, `Size`, `TyAndLayout`, and `Variants`. It also depends on `TyAbiInterface` callbacks to fetch fields and variant layouts.

## Integration Points
The public method is meant for ABI-specific target code and unit tests. It bridges high-level Rust type layout and low-level register assignment by returning a `Reg` when a layout can be represented homogeneously.

## Risks
The calculation is sensitive to padding, ZST handling, unions, and enum variant offsets. A wrong positive result can produce an ABI mismatch; a wrong negative result can miss optimization or target-required calling conventions. The file intentionally ignores 1-ZST fields but not arbitrary padding, which must stay aligned with ABI rules.

## Test/Build Signals
The method is compiled only with `nightly`. Useful signals are target ABI tests that exercise homogeneous aggregate passing, plus unit tests that call this public method directly. Debug tracing instrumentation is present on `homogeneous_aggregate`.
