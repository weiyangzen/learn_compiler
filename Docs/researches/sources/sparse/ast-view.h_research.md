# Research: sources/sparse/ast-view.h

## Purpose
This header exposes the GTK AST viewer entry point.

## Important APIs/data structures
It declares `treeview_main(struct symbol_list *syms)` and includes GTK plus sparse `lib.h`.

## Control flow
There is no control flow; the header provides the function contract for launching the viewer.

## Dependencies
It depends on GTK and sparse symbol-list declarations from `lib.h`.

## Integration points
Optional GTK tools include this header to invoke the AST tree view over parsed symbols.

## Risks
Including GTK in the public header means any consumer must be built with GTK cflags. The function takes ownership of no data explicitly, so callers must keep symbols alive while the GTK loop runs.

## Test/build signals
Successful GTK-enabled build of `test-inspect` confirms the declaration and dependencies are usable.
