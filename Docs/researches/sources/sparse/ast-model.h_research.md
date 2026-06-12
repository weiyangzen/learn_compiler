# Research: sources/sparse/ast-model.h

## Purpose
This header defines the `AstNode` GObject type and inline helpers for building nodes in the GTK AST tree model.

## Important APIs/data structures
It defines GType macros, column enum values, `AstNode`, `AstNodeClass`, `ast_get_type`, `ast_new`, `ast_append_child`, and `ast_append_attribute`. `AstNode` stores parent, index, display text, lazy inspector callback, sparse object pointer, child array, and stamp.

## Control flow
Inline helpers append child nodes to a parent `GArray`, skipping null pointers for child object links but always adding attributes.

## Dependencies
It depends on `<gtk/gtk.h>` and sparse `lib.h`.

## Integration points
This is the shared contract for `ast-model.c`, `ast-inspect.c`, and `ast-view.c`.

## Risks
The column enum includes `AST_COL_RECORD`, `AST_COL_NAME`, and `AST_N_COLUMNS`, but the implementation reports one column. Text ownership is mixed between literals and `g_strdup_printf` results, which matters because finalize does not free all node memory.

## Test/build signals
Building the GTK-gated `test-inspect` target confirms the declarations match implementation and GTK headers.
