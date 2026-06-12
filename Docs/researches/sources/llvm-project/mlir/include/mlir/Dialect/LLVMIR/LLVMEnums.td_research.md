# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/LLVMEnums.td

## Purpose

`LLVMEnums.td` defines enum and bit-enum attributes/properties used by the LLVM dialect. It maps MLIR textual spellings and C++ enum classes to LLVM IR enum concepts for assembly, atomics, calling conventions, comparisons, linkage, debug info, fastmath, memory effects, and more.

## Important APIs and Data Structures

- `LLVM_EnumAttrCase`, `LLVM_EnumAttr`, and `LLVM_CEnumAttr` are local helpers that record MLIR spellings and corresponding LLVM enumerants.
- Major enums include asm dialect, atomic binary ops and orderings, calling conventions, tail calls, debug emission/name table/flags/subprogram flags, integer overflow flags, fastmath flags, FCmp/ICmp predicates, linkage, comdat, unnamed address, visibility, mod-ref info, frame pointer, and additional LLVM option enums later in the file.
- Dialect attributes wrap selected enum values, such as calling convention, linkage, tail call kind, fastmath flags, and overflow flags.

## Control Flow

TableGen generates C++ enum declarations, parsing/printing helpers, enum attributes, properties, and conversion metadata. Some MLIR enums declare unsupported LLVM sentinel values so import from LLVM IR can reject values that have no MLIR representation.

## Dependencies

The file includes `LLVMDialect.td` and `mlir/IR/EnumAttr.td`. It depends on LLVM enum names being stable enough for generated LLVM IR conversion tables.

## Integration Points

Generated enums are included through LLVM attribute and operation headers. LLVM IR import/export generation uses the `llvmClassName`, `llvmEnumerant`, and unsupported-case metadata to convert between MLIR and LLVM IR APIs.

## Risks

Numeric values must match LLVM's corresponding enums where specified. Unsupported sentinel handling must be complete to avoid accepting invalid LLVM values. Textual spellings are part of MLIR IR compatibility and should not be changed casually.

## Test and Build Signals

Build signals include generated `LLVMOpsEnums.h.inc` and `.cpp.inc`. Test signals include parse/print coverage for enum attributes, LLVM IR import/export conversion tests, rejection of unsupported sentinels, and bit-enum round trips for fastmath, debug flags, and overflow flags.
