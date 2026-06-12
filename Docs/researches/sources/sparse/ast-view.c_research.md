# Research: sources/sparse/ast-view.c

## Purpose
This file creates and runs the GTK window used to browse sparse AST symbols.

## Important APIs/data structures
Key functions are `create_view_and_model` and public `treeview_main`. The root `AstNode` is created with `inspect_symbol_list`, then bound to a `GtkTreeView` with a text cell renderer.

## Control flow
`treeview_main` creates a window, scroll container, model-backed tree view, installs a delete handler, shows all widgets, and enters `gtk_main`.

## Dependencies
It depends on GTK, `ast-model.h`, `ast-inspect.h`, and sparse `struct symbol_list`.

## Integration points
The Makefile builds this into optional `test-inspect` when GTK is available. It is the UI layer over `ast-model.c` and `ast-inspect.c`.

## Risks
The view binds the renderer to `AST_COL_NAME`, so it inherits the model/header column mismatch risk. It unrefs the root after assigning it to the view, relying on GTK model ownership.

## Test/build signals
The optional `test-inspect` target and manual GTK launch are the main signals; there is no headless behavior check in this subset.
