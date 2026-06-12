# Research: sources/sparse/ast-inspect.h

## Purpose
This header declares the AST inspection callbacks used by the GTK tree model and view.

## Important APIs/data structures
The API consists of six inspector functions for symbols, symbol lists, statements, statement lists, expressions, and expression lists. All accept an `AstNode *`.

## Control flow
There is no runtime logic in the header. It establishes callback signatures consumed by `ast-model.c` and `ast-view.c`.

## Dependencies
It includes `ast-model.h`, which brings in GTK and sparse library declarations.

## Integration points
The declarations connect the AST expansion implementation to the viewer seed and lazy tree model callbacks.

## Risks
Any mismatch between declared and implemented inspector signatures breaks optional GTK builds. Including `ast-model.h` makes this header GTK-dependent.

## Test/build signals
Successful `test-inspect` compilation under `HAVE_GTK=yes` is the primary signal.
