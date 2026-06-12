# Research: sources/llvm-project/polly/lib/External/isl/include/isl/ast_build.h

## Purpose
`ast_build.h` declares the builder API that converts isl schedules, schedule maps, sets, and affine expressions into AST expressions and nodes.

## Important APIs/Data Structures
The central opaque type is `isl_ast_build`. Options control atomic upper bounds, preferred positive division forms, min/max detection, nested-bound exploitation, coscheduled grouping, separation-bound mode, stride scaling, else generation, and OR generation. Builder APIs allocate builders, create builders from context sets, restrict contexts, set options and iterator ids, install callbacks around domains, loops, marks, and leaves, and construct expressions or nodes from sets, piecewise affine objects, multi-affine accesses/calls, schedules, and schedule maps.

## Control Flow
The header has no executable flow, but the intended runtime sequence is allocate or create a build context, configure options/callbacks/iterators, then ask it to build expressions or AST nodes from schedule-like inputs. Callback setters return updated builder objects following isl ownership conventions.

## Dependencies
It includes isl context, set, AST, and schedule headers. Declarations reference `isl_space`, `isl_union_map`, `isl_id_list`, `isl_pw_aff`, `isl_pw_multi_aff`, `isl_multi_pw_aff`, `isl_schedule`, and `isl_ast_node`.

## Integration Points
This API bridges polyhedral schedule representations and generated ASTs. It is a key integration point between schedule construction, affine access functions, and code generation through `ast.h`.

## Risks
AST generation is sensitive to context restrictions, iterator identity, schedule-space consistency, and option combinations. Callback ownership is nontrivial because callbacks may receive and return owned AST nodes or ids.

## Test/Build Signals
Tests should build nodes from schedules and schedule maps under different option settings, verify iterator naming and callback behavior, and ensure generated ASTs print correctly through `ast.h`.
