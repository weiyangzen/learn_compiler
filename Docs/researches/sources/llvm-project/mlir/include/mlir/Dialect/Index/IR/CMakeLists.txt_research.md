# Research: sources/llvm-project/mlir/include/mlir/Dialect/Index/IR/CMakeLists.txt

## Purpose

This CMake file defines the TableGen generation pipeline for the Index dialect IR layer. It generates enum declarations/definitions, attribute declarations/definitions, operation and dialect headers, and dialect documentation.

## Important APIs and Data Structures

- `set(LLVM_TARGET_DEFINITIONS IndexEnums.td)` selects enum and attribute source definitions.
- `mlir_tablegen(IndexEnums.h.inc -gen-enum-decls)` and `.cpp.inc -gen-enum-defs` generate enum APIs.
- `mlir_tablegen(IndexAttrs.h.inc -gen-attrdef-decls -attrdefs-dialect=index)` and `.cpp.inc` generate attribute APIs.
- `add_mlir_dialect(IndexOps index)` generates op and dialect declarations from `IndexOps.td`.
- `add_mlir_doc(IndexOps IndexOps Dialects/ -gen-dialect-doc)` builds docs.

## Control Flow

CMake first generates enum and attribute include fragments from `IndexEnums.td`, then invokes the standard dialect macro for `IndexOps.td`, then registers documentation generation. Generated fragments are included by `IndexAttrs.h`, `IndexDialect.h`, and `IndexOps.h`.

## Dependencies

The file depends on MLIR CMake macros, TableGen, `IndexEnums.td`, `IndexOps.td`, and the `index` dialect name. The attribute generation depends on enum definitions because the compare predicate attribute wraps an enum.

## Integration Points

Downstream C++ code includes generated Index dialect classes through the public headers. Build systems rely on this CMake file to keep generated headers in sync with ODS/TableGen source changes.

## Risks

Changing generation order or dialect names can create missing include fragments or attributes generated for the wrong dialect. Documentation generation must reference the same op source as dialect generation to avoid stale public docs.

## Test and Build Signals

Build signals include successful generation of `IndexEnums.*.inc`, `IndexAttrs.*.inc`, `IndexOps*.inc`, and docs. Downstream compilation of Index dialect users verifies that generated declarations and definitions agree.
