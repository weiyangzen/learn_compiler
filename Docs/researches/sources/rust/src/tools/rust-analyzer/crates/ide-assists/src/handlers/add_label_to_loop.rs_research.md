# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/add_label_to_loop.rs

## Purpose
This handler adds a loop label to an unlabeled `loop`, `while`, or `for` expression and updates unlabeled `break`/`continue` expressions inside that loop to target the new label.

## Important APIs/Data Structures
`add_label_to_loop` is the handler. `loop_token` finds the loop keyword token. `insert_label_after_token` appends a label after a `break` or `continue` token. The handler uses syntax-editor annotations for snippets and then starts rename mode.

## Control Flow
The handler locates `ast::AnyHasLoopBody`, finds its loop keyword, and rejects already labeled loops or cursors not on the loop keyword. The edit inserts `'l: ` before the loop keyword. It then scans the loop body with `for_each_break_and_continue_expr`, inserting ` 'l` after each relevant break/continue token. If snippets are supported, each generated lifetime label receives placeholder annotations. Finally it adds file edits and calls `builder.rename()`.

## Dependencies
It depends on `ide_db::syntax_helpers::node_ext::for_each_break_and_continue_expr`, `SourceChangeBuilder`, syntax AST loop traits, `SyntaxEditor`, and local assist APIs.

## Integration Points
The assist registers `AssistId::generate("add_label_to_loop")`. Snippet capability comes from `AssistConfig`, and rename integration lets the user rename all inserted labels as a linked edit workflow.

## Risks
Correct break/continue selection depends on helper logic respecting nested loops and existing labels. Snippet placeholder ordering is user-facing. The assist only applies on the loop keyword range, not arbitrary positions inside the loop.

## Test/Build Signals
Local tests cover adding labels to loops, while loops, and for loops; nested flow-control cases; snippet output; and non-applicability for already labeled loops or cursor positions away from supported targets.
