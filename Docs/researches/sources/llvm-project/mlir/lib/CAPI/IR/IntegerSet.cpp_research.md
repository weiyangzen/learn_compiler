# Research: sources/llvm-project/mlir/lib/CAPI/IR/IntegerSet.cpp

## Purpose
This file implements C API wrappers for MLIR `IntegerSet`. It provides construction, replacement, comparison, printing, dumping, and structural access to dimensions, symbols, inputs, constraints, equalities, and inequalities.

## Important APIs/data structures
The main handle is `MlirIntegerSet`, backed by C++ `mlir::IntegerSet`. Related handles include `MlirContext`, `MlirAffineExpr`, and `MlirStringCallback`. Constraint lists are passed as C arrays of affine expressions plus parallel boolean equality flags.

## Control Flow
The functions unwrap `MlirIntegerSet` into value-like C++ `IntegerSet` objects. Construction converts constraint arrays with `unwrapList` and equality flags with `ArrayRef`. Replacement unwraps dimension and symbol replacement arrays based on the source set's counts, then calls `replaceDimsAndSymbols`. Printing uses `CallbackOstream`; accessors query counts, individual constraints, and equality/inequality flags.

## Dependencies
The file includes public C headers for integer sets and affine expressions, C API wrappers for affine expressions, IR, integer sets, and utilities, and the C++ `mlir/IR/IntegerSet.h` header.

## Integration Points
Integer sets are used by affine constructs and can be embedded in builtin integer-set attributes via `BuiltinAttributes.cpp`. The C API representation lets external clients build and inspect affine constraint systems without exposing C++ templates.

## Risks
The C arrays passed to constructors and replacement functions must match the declared counts. Accessors do not bounds-check `pos`. Equality flags must align one-to-one with constraints. Replacements use the original set's dim/symbol counts, so insufficient replacement arrays cause invalid memory reads.

## Test/build signals
Build coverage is through `MLIRCAPIIR`. Tests should build empty and non-empty sets, print them, replace dims/symbols, compare sets, count constraints/equalities/inequalities, and round-trip through `IntegerSetAttr`.
