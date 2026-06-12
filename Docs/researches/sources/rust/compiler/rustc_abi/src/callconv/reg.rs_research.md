# Research: sources/rust/compiler/rustc_abi/src/callconv/reg.rs

## Purpose
`reg.rs` defines the abstract register classes used by call-convention layout decisions. It represents integer, floating-point, and vector register units with enough size and alignment information for ABI lowering.

## Important APIs/Data Structures
The core types are `RegKind` and `Reg`. `RegKind` has `Integer`, `Float`, and `Vector { hint_vector_elem }`. `Reg` stores a `kind` and `Size`. Constructor helpers create common integer and float registers, and `Reg::opaque_vector` creates a vector register with an `i8` element hint.

## Control Flow
The `reg_ctor!` macro defines fixed-width constructors. `Reg::align` maps the register kind and bit width to the target data layout: integer sizes select `i1` through `i128` alignments, float sizes select `f16` through `f128`, and vectors delegate to `llvmlike_vector_align`.

## Dependencies
The file depends on `Align`, `HasDataLayout`, `Integer`, `Primitive`, and `Size`. With the `nightly` feature it derives `StableHash` via `rustc_macros`.

## Integration Points
These register descriptors are consumed by `callconv.rs` homogeneous aggregate classification and by downstream ABI/codegen code that must decide how a value is passed or returned. Vector element hints are explicitly optimization hints and may be ignored by backends.

## Risks
Unsupported integer or float sizes panic in `Reg::align`, so callers must only construct target-supported register widths. Vector alignment depends on LLVM-like data layout rules, making target data layout correctness important.

## Test/Build Signals
Compilation with and without `nightly` covers derive gating. ABI tests that inspect register classification and vector alignment indirectly exercise these constructors and `Reg::align`.
