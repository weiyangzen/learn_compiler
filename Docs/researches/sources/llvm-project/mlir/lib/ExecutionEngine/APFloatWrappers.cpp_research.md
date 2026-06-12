# Research: sources/llvm-project/mlir/lib/ExecutionEngine/APFloatWrappers.cpp

## Purpose
This file exposes LLVM `APFloat` software floating-point operations through a C ABI runtime library for MLIR-generated code. It lets lowered MLIR call precise software implementations for floating arithmetic, conversions, comparisons, predicates, and printing when native hardware types or semantics are insufficient.

## Important APIs/data structures
- Exported symbols include `_mlir_apfloat_add`, `_mlir_apfloat_subtract`, `_mlir_apfloat_multiply`, `_mlir_apfloat_divide`, `_mlir_apfloat_remainder`, `_mlir_apfloat_convert`, integer conversion helpers, `_mlir_apfloat_compare`, `_mlir_apfloat_neg`, `_mlir_apfloat_abs`, predicate helpers, `_mlir_apfloat_fused_multiply_add`, and min/max variants.
- `printApFloat` prints a value by converting it to `double`.
- The ABI passes floating values as zero-extended `uint64_t` bit patterns plus an `int32_t` `APFloatBase::Semantics` selector.
- Export visibility is controlled by `MLIR_APFLOAT_WRAPPERS_EXPORT`.

## Control Flow
Each function maps the integer semantics enum to `fltSemantics`, derives the bit width, constructs `APFloat` from an `APInt`, performs the requested operation with nearest-ties-to-even where rounding is needed, bitcasts the result back to `APInt`, and returns the zero-extended 64-bit bits. Conversions to integer use `APSInt`; conversions from integer use `APInt` signedness information. Predicates construct an `APFloat` and return the corresponding `isFinite`, `isInfinity`, `isNormal`, or `isNaN` result.

## Dependencies
The implementation depends on LLVM `APFloat`, `APSInt`, and support headers. It is built as `mlir_apfloat_wrappers` on Linux and Darwin through the execution-engine CMake file and may be linked by runner utilities.

## Integration Points
The arith-to-APFloat lowering path emits calls to these C ABI functions. `mlir_c_runner_utils` and `mlir_runner_utils` can link this library on supported platforms so JIT/execution tests can resolve the symbols dynamically.

## Risks
Only nearest-ties-to-even rounding is supported, noted by TODOs in conversion paths. All values must fit within the 64-bit bit-pattern ABI, which is appropriate for currently handled semantics but important for callers. `fusedMultiplyAdd` asserts `opOK`; non-OK status would abort in assertions. `printApFloat` loses display precision for wider/odd semantics by converting to double.

## Test/build signals
Build signals are the shared `mlir_apfloat_wrappers` target and link visibility settings that hide LLVM symbols to avoid ODR issues. Tests should cover arithmetic, conversion, comparison, denormal flushing, predicates, FMA, min/max NaN behavior, and dynamic loading with runner utilities on Linux/Darwin.
