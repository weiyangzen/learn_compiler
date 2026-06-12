# Research: sources/llvm-project/polly/lib/External/isl/codegen.c

## Purpose
`codegen.c` is a standalone isl tool that reads either a schedule tree or schedule-map input and prints generated C AST code that scans the schedule domain.

## Important APIs/data structures
It defines `struct options` with isl options plus global `atomic` and `separate` AST-loop options. Helpers include `universe`, `set_universe`, `set_options`, `construct_ast_from_union_map`, `node_set_options`, `schedule_set_options`, and `construct_ast_from_schedule`. It uses `isl_ast_build`, `isl_ast_node`, `isl_schedule`, `isl_schedule_node`, `isl_union_map`, and `isl_union_set`.

## Control flow
The tool configures AST generation options, reads the first object from stdin, and dispatches based on object type. For map/union-map input, it reads a context and options relation, applies global atomic/separate overrides, and builds an AST from the schedule map. For schedule-tree input, it optionally rewrites band members with a global loop type and builds the AST from the schedule. The AST is printed in C format.

## Dependencies
It depends on isl AST, schedule, stream, set/map, option, and printer APIs.

## Integration points
This tool exercises the same isl AST generation subsystem that Polly later consumes through `IslAst` and `IslNodeBuilder`, though it emits C text rather than LLVM IR.

## Risks
Input format is overloaded: maps require additional context/options objects, schedules do not. Global atomic/separate overrides intentionally discard existing options of those names. Unsupported first-object types fail with an isl error.

## Test/build signals
Tests should cover schedule-map input, schedule-tree input, `--atomic`, `--separate`, min/max detection, and expected C-format AST output.
