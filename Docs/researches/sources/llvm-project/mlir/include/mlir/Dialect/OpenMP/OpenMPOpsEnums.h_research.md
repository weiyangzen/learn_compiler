# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenMP/OpenMPOpsEnums.h

## Purpose
Exposes generated C++ enum and enum-attribute declarations used by OpenMP operation and attribute definitions.

## Important APIs/Data Structures
The file includes LLVM support utilities and expands `mlir/Dialect/OpenMP/OpenMPOpsEnums.h.inc`. Important generated entities include OpenMP clause and modifier enums referenced by ODS-generated operations and attributes.

## Control Flow
There is no executable control flow. The header controls compile-time inclusion order for generated enum declarations and associated helper functions such as stringify/parse support emitted by MLIR TableGen.

## Dependencies
Depends on `mlir/Support/LLVM.h`, `llvm/ADT/StringRef.h`, `llvm/ADT/bit.h`, and `llvm/Support/raw_ostream.h`, which generated enum code commonly uses for string conversion, bit enums, and diagnostics.

## Integration Points
Included by OpenMP attribute headers and C++ implementation files that need enum values, enum attributes, or printer/parser support. It forms the typed bridge between TableGen enum cases and user-visible OpenMP assembly syntax.

## Risks
Generated enum names and numeric values are ABI/API sensitive within the compiler. Reordering or renaming enum cases in the generating TableGen inputs can break textual IR compatibility, verifier logic, or downstream switches.

## Test/Build Signals
Successful generation and compilation of `OpenMPOpsEnums.h.inc` is required. Parser/printer tests for clauses and attributes using enum values are the best behavioral signal.
