# Research: sources/llvm-project/polly/lib/External/isl/isl_ast.c

## Purpose

This file implements isl AST expression and AST node ownership, construction, inspection, mutation, traversal, C/YAML printing, YAML reading, macro discovery, and C-string conversion. It is the runtime support layer for generated AST objects used by isl code generation.

## Important APIs/Data Structures

- `isl_ast_print_options` stores print callbacks for user nodes and for nodes with reference-counted copy-on-write semantics.
- `isl_ast_expr` supports integer, identifier, and operation expressions. Operation expressions carry an `isl_ast_expr_op_type` and an `isl_ast_expr_list`.
- `isl_ast_node` supports for, if, block, mark, and user nodes, plus optional annotations and reference-counted copy-on-write.
- Constructors include `isl_ast_expr_from_id`, `isl_ast_expr_from_val`, arithmetic/logical expression builders, access/call builders, `isl_ast_node_alloc_for`, `isl_ast_node_alloc_if`, `isl_ast_node_block_from_children`, `isl_ast_node_alloc_mark`, and `isl_ast_node_user_from_expr`.
- Traversal APIs include `isl_ast_node_foreach_descendant_top_down` and `isl_ast_node_map_descendant_bottom_up`.
- Printing/reading APIs include `isl_printer_print_ast_expr`, `isl_printer_print_ast_node`, `isl_stream_read_ast_expr`, and `isl_stream_read_ast_node`.
- Macro APIs include `isl_ast_expr_op_type_set_print_name`, `isl_ast_expr_op_type_print_macro`, `isl_ast_expr_print_macros`, and `isl_ast_node_print_macros`.

## Control Flow

Expression management follows reference-counted copy-on-write. Copy increments `ref`, free decrements and recursively frees payloads, and mutation helpers take/restore argument lists so unique expressions can be modified in place while shared expressions are duplicated. Equality compares type, value/id identity, operation type, and argument lists.

Node management mirrors expression handling. Constructors allocate partial nodes, setter templates fill fields, and getter/check helpers enforce node type. Degenerate for nodes store only iterator, init, and body; condition and increment getters synthesize `iterator <= init` and `1`.

Traversal is implemented by a generic depth-first `traverse` function with enter/leave callbacks. Top-down traversal calls a user predicate at entry and can skip subtrees. Bottom-up traversal always descends first and lets a user mapper replace nodes on leave.

C expression printing uses operator strings, precedence, associativity, and readability rules to decide parentheses. Special cases print calls, array accesses, `floord`, min/max reductions, conditionals, and member access. C node printing handles for loops, degenerate for declarations, if/else formatting, block insertion, marks as comments, and user callback overrides.

ISL-format printing emits YAML-like mappings or sequences. Reading assumes keys appear in the same order as printing. Block nodes are detected by sequence tokens; other node types are detected by their first mapping key. Expression and node readers reconstruct objects from stream tokens and fail on unexpected keys.

Macro discovery recursively scans expressions/nodes for min, max, and floor-division operations that require C macro definitions. Printer notes store custom operation names and "printed once" state.

## Dependencies

- Public isl APIs for IDs, streams, values, printers, options, and lists.
- Private AST definitions from `isl_ast_private.h`.
- Generic list templates `isl_list_templ.c` and YAML list reader templates.
- Setter templates from `isl_ast_node_set_field_templ.c`.
- Key extraction template `extract_key.c`.
- Printer note APIs for storing custom operation names and once-only macro state.

## Integration Points

This file is central to isl AST consumers: schedule/codegen layers build AST nodes and expressions, printers serialize them to C or isl YAML, and tools can read YAML back into AST structures. Print options let downstream code override user-node or for-node formatting while reusing the default traversal and expression printer.

The C printer depends on global isl options such as iterator type, always-print-block, print outermost block, and print macro once. The macro APIs integrate with generated C output by emitting helper macros for operations not native to C syntax.

## Risks

- YAML readers require the exact key order emitted by the printer; accepting reordered mappings would require extra parsing logic.
- Operation printing assumes correct arity; invalid operation argument counts trigger internal errors or malformed output.
- Copy-on-write take/restore helpers temporarily detach child lists/nodes; failing to restore on all paths would corrupt objects.
- Identifier expression equality compares `isl_id *` identity rather than name equality.
- Degenerate for nodes intentionally omit stored condition/increment; consumers must use getters rather than reading fields directly.
- Printer notes store heap strings and state; note allocation failures free the printer and propagate null.

## Test/Build Signals

- Tests should cover refcounted copy/free, copy-on-write mutation, expression equality, substitution by ID, degenerate and regular for nodes, if/else/block/mark/user printing, callback print overrides, traversal skip/replace behavior, C precedence parentheses, macro detection/printing, YAML print-read round trips, and unsupported output formats.
- Build signals include successful template inclusion for AST lists, YAML readers, setter functions, and key extraction.
