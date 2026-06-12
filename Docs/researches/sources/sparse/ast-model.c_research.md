# Research: sources/sparse/ast-model.c

## Purpose
This file implements `AstNode` as a custom `GObject` that also implements `GtkTreeModel`, allowing sparse AST objects to be displayed lazily in a GTK tree.

## Important APIs/data structures
Important functions include `ast_get_type`, `ast_new`, `ast_tree_model_init`, and the `GtkTreeModelIface` callbacks for iter/path/value/child navigation. Internal helpers include `inspect_child_node`, `ast_nth_child`, and `ast_set_iter`.

## Control flow
The GType is registered once, then each node stores parent/index/text/pointer/inspect callback/child array. Tree model callbacks translate GTK paths and iters into `AstNode` pointers; before reporting children or values, they invoke the node's `inspect` callback once to populate children.

## Dependencies
It depends on GTK/GObject, GLib arrays, `ast-model.h`, and inspector callback contracts.

## Integration points
`ast-view.c` passes an `AstNode` root into `gtk_tree_view_new_with_model`, and `ast-inspect.c` supplies the lazy expansion callbacks.

## Risks
`ast_finalize` contains a FIXME and does not free all node memory. The model reports one column but `ast_get_value` checks `column != 1`, while the header defines `AST_COL_NAME` as 1; this column mismatch is a likely viewer bug. Iterator stamp validation is not used.

## Test/build signals
Optional `test-inspect` compilation confirms interface availability. Runtime GTK tree expansion is needed to catch column and lazy-inspection issues.
