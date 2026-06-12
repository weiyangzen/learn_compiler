# Research: sources/llvm-project/polly/lib/External/isl/isl_ast_private.h

## Purpose
`isl_ast_private.h` defines the private in-memory representation of isl AST expressions, AST nodes, and AST print options. It provides internal constructors, setters, list template declarations, and stream readers used by the AST implementation and code generator.

## Important APIs/Data Structures
- `struct isl_ast_expr` is refcounted and stores an isl context plus one of three expression forms: integer value (`isl_val *`), identifier (`isl_id *`), or operation with `enum isl_ast_expr_op_type` and an `isl_ast_expr_list`.
- Expression helpers include integer allocation, operation allocation, adding operation arguments, binary operation allocation, and stream reading.
- `struct isl_ast_node` is refcounted and stores one of block, if, for, user, or mark variants, plus an optional annotation id.
- Node variants store child lists, guards/branches, loop iterator/init/cond/inc/body plus a degenerate bit, user expressions, or mark ids with marked nodes.
- Node helpers allocate for/if/block/mark nodes, build a node from a node list, set for fields, set if then-branch, mark degenerate loops, and read nodes from streams.
- `struct isl_ast_print_options` holds callbacks for custom `for` and user-node printing.

## Control Flow
- Codegen creates AST nodes through the declared allocation helpers rather than constructing public objects directly.
- Loop nodes are first allocated with an iterator id, optionally marked degenerate, then completed by setting init, condition, increment, and body.
- Guarded subtrees become `if` nodes with a guard expression and then branch; blocks are produced when multiple child nodes must be returned as one AST node.
- Printer options route `for` and user-node printing through optional callbacks while normal list printing uses `isl_ast_node_list_print`.

## Dependencies
- Includes public isl AST, affine, set, map, vector, list, and stream headers.
- Uses `isl_list_templ.h` twice after defining `EL` for `isl_ast_expr` and `isl_ast_node`.
- Implementations are spread across AST source files and the field setter template; this header is the private structural contract.

## Integration Points
- `isl_ast_codegen.c` allocates and completes nodes through these declarations while lowering schedules.
- `isl_ast_graft.c` inspects node types and directly extends block/if internals while materializing guards.
- Print and stream code use the private structures to serialize, parse, and render ASTs.
- Public `isl/ast.h` exposes opaque handles; this header is for internal users that need access to representation details.

## Risks
- Private consumers can directly access union fields, so changing struct layout or variant invariants has broad internal impact.
- Degenerate `for` nodes permit `cond` and `inc` to be null; code that assumes all loop fields are present can crash or print invalid output.
- `else_node` may be null for `if` nodes, and branch-extension logic must handle that explicitly.
- Reference counting and ownership transfer must be observed for every embedded `isl_val`, `isl_id`, expression list, node list, and child node.

## Test/Build Signals
- Compilation verifies template-generated list and setter declarations match the implementation.
- AST parser/printer tests should cover all expression and node variants, including degenerate loops, missing else branches, user nodes, marks, blocks, and annotations.
- Codegen tests that print generated ASTs indirectly validate constructor and field-setting behavior.
