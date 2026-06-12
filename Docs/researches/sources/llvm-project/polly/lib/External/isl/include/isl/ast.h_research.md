# Research: sources/llvm-project/polly/lib/External/isl/include/isl/ast.h

## Purpose
`ast.h` declares isl's abstract syntax tree expression and node APIs. It supports constructing arithmetic/logical expressions, inspecting generated loop/if/block/user nodes, printing ASTs, and customizing AST printing.

## Important APIs/Data Structures
Important opaque types are `isl_ast_expr`, `isl_ast_node`, and `isl_ast_print_options`, with enums from `ast_type.h`. Expression constructors include value/id expressions and operators such as negation, arithmetic, division variants, boolean connectives, comparisons, array access, calls, and address-of. Node APIs cover user nodes, for-loops, if-statements, blocks, marks, annotations, descendant traversal, bottom-up mapping, and C/string printing. Print options allow custom user-node and for-loop printers.

## Control Flow
The header declares object lifecycle functions, then inspection and transformation APIs. Traversal APIs use callbacks: top-down descendant traversal can stop based on `isl_bool`, while bottom-up mapping returns replacement nodes. Printing APIs thread an `isl_printer` and optional print options through AST structures.

## Dependencies
It includes isl context, AST type, ID, ID-to-AST-expression map, value, list, and printer headers. APIs refer to `isl_ctx`, `isl_id`, `isl_val`, `isl_ast_expr_list`, `isl_ast_node_list`, `isl_id_to_ast_expr`, and `isl_printer`.

## Integration Points
AST nodes are produced by `ast_build.h` from schedules and maps, then consumed by code generators or printers. Macro-printing helpers integrate with C output generation for min/max and operator macros.

## Risks
Callers must respect node and expression kinds before using kind-specific accessors. Ownership annotations matter heavily when replacing descendants or installing print options. Custom printers can break generated C formatting if they do not return valid printers.

## Test/Build Signals
Build coverage includes C and C++ consumers of AST APIs. Runtime signals include generated AST strings/C strings, correct traversal callback behavior, node-kind accessors, and custom printer hooks.
