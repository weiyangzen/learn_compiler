# Research: sources/llvm-project/polly/lib/External/isl/include/isl/ast_type.h

## Purpose
`ast_type.h` declares forward types and enums for isl AST expressions, AST nodes, loop annotations, and print options.

## Important APIs/Data Structures
The header defines opaque `isl_ast_expr` and `isl_ast_node` structs. `enum isl_ast_expr_op_type` lists expression operators including logical, arithmetic, division/remainder, conditional/select, comparisons, calls, access, member, and address-of. Compatibility macros map older `isl_ast_op_*` names to `isl_ast_expr_op_*`. `enum isl_ast_expr_type`, `enum isl_ast_node_type`, and `enum isl_ast_loop_type` classify expressions, nodes, and loop generation hints. It declares `isl_ast_print_options`, `isl_ast_expr` list type, and exported `isl_ast_node` list type.

## Control Flow
No runtime flow exists. The header is a compact type contract used by AST builders, printers, and bindings.

## Dependencies
It includes `isl/list.h` for list macros and relies on isl export annotations. C++ compatibility is provided with `extern "C"` guards.

## Integration Points
`ast.h` and `ast_build.h` include or depend on these enums for kind-specific APIs. The compatibility macros support code using older AST operator names.

## Risks
Enum value stability matters for ABI and generated bindings. The explicit `isl_ast_node_for = 1` means consumers should not assume all enum values are dense from zero.

## Test/Build Signals
Successful compilation of AST consumers and generated bindings is the primary signal. Runtime tests should exercise operator-kind and node-kind accessors against these enum values.
