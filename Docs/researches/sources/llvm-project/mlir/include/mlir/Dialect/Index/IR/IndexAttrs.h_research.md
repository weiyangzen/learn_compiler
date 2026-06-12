# Research: sources/llvm-project/mlir/include/mlir/Dialect/Index/IR/IndexAttrs.h

## Purpose

`IndexAttrs.h` is the public C++ include surface for Index dialect attributes. It includes the generated enum declarations and generated attribute classes used by Index operations.

## Important APIs and Data Structures

- Includes `mlir/IR/Attributes.h` for MLIR attribute base types.
- Includes `IndexEnums.h.inc` for generated compare predicate enum support.
- Defines `GET_ATTRDEF_CLASSES` before including `IndexAttrs.h.inc`, which expands generated attribute class declarations.

## Control Flow

This header is included by Index dialect operation headers. C++ compilation expands generated enum and attribute declarations so users can reference attributes such as the compare predicate attribute generated from `IndexEnums.td`.

## Dependencies

The file depends on TableGen outputs from `Index/IR/CMakeLists.txt`. It assumes `IndexEnums.h.inc` and `IndexAttrs.h.inc` were generated before compilation.

## Integration Points

`IndexOps.h` includes this file so generated op classes can use Index-specific attributes. Parser, printer, folder, and canonicalization implementations can also include it when inspecting or creating Index dialect attributes.

## Risks

The header has no fallback if generated include files are missing or stale. Enum declarations must be included before attribute classes that reference them. Include guard names must remain stable to avoid duplicate generated class declarations.

## Test and Build Signals

Build signals include successful compilation of files including `IndexOps.h` and successful generation of `IndexAttrs.h.inc`. Test signals include parsing and printing Index enum-backed attributes, especially the compare predicate used by `index.cmp`.
