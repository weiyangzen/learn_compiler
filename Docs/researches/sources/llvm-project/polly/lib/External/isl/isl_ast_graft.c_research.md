# Research: sources/llvm-project/polly/lib/External/isl/isl_ast_graft.c

## Purpose
`isl_ast_graft.c` implements `isl_ast_graft`, an intermediate AST representation used during isl code generation. A graft wraps an `isl_ast_node` together with pending guard constraints that still need to be enforced and enforced constraints that the subtree already guarantees through generated loops. This lets code generation hoist guards, fuse nodes, insert `if` nodes late, and preserve ordering constraints while composing AST fragments.

## Important APIs/Data Structures
- `struct isl_ast_graft` contains `ref`, `node`, `guard`, and `enforced`.
- List support is generated through `isl_list_templ.c`/`isl_list_read_templ.c` with `EL_BASE ast_graft`.
- Allocation and lifetime functions include `isl_ast_graft_alloc`, `isl_ast_graft_alloc_domain`, private `graft_alloc`, static `isl_ast_graft_copy`, and `isl_ast_graft_free`.
- Composition APIs include `isl_ast_graft_alloc_from_children`, `isl_ast_graft_list_fuse`, `isl_ast_node_from_graft_list`, `isl_ast_graft_insert_for`, and `isl_ast_graft_insert_mark`.
- Constraint APIs include `isl_ast_graft_add_guard`, `isl_ast_graft_enforce`, `isl_ast_graft_list_extract_hoistable_guard`, `isl_ast_graft_list_extract_shared_enforced`, `isl_ast_graft_list_gist_guards`, `isl_ast_graft_list_unembed`, and `isl_ast_graft_list_preimage_multi_aff`.

## Control Flow
- New call-domain grafts are created by `isl_ast_graft_alloc_domain`, which asks `isl_ast_build_call_from_executed` for a user/call AST node and wraps it with universe guard/enforced sets.
- Child grafts are fused by extracting a hoistable guard, simplifying child guards against it, inserting pending guard nodes, extracting child AST nodes, then storing the hoisted guard/enforced constraints on the parent graft.
- Pending guards are materialized by `insert_pending_guard_nodes`; it can create `if` nodes, split disjunctive guards if `allow_or` is disabled, and extend existing then/else branches when guard subset relationships permit.
- `isl_ast_graft_list_merge` merges ordered graft lists, optionally reordering disjoint guarded suffixes and fusing grafts with identical guards.
- Final conversion with `isl_ast_node_from_graft_list` inserts any remaining guards and extracts a block/singleton node list.
- Printing and stream reading mirror each other using fields `guard`, `enforced`, and `node`.

## Dependencies
- Includes `isl_ast_private.h` for AST node internals, `isl_ast_build_expr.h` for guard expressions, and `isl_ast_build_private.h` for build domain/generated context.
- Uses `isl_set_to_ast_graft_list.h` to group grafts by identical guards.
- Depends on isl set/basic-set operations for hulls, gists, alignment, preimages, parameter projection, disjointness, and subset checks.
- Reads AST build options for `allow_or`, `allow_else`, and nested-bound exploitation through the build context.

## Integration Points
- `isl_ast_codegen.c` constructs and manipulates grafts at nearly every recursive generation boundary.
- `isl_ast_graft_private.h` exposes this file's APIs to codegen without making graft internals public to external isl users.
- AST node constructors/setters from `isl_ast_private.h` are used to allocate `if`, `block`, `mark`, and `for` wrappers.
- Printer and stream support integrate grafts with isl textual diagnostics and list serialization.

## Risks
- The `guard` and `enforced` fields have different semantics; confusing "must still be generated" with "already generated" can either over-guard or under-guard emitted ASTs.
- Branch extension in `insert_pending_guard_nodes` mutates AST node internals directly (`then`/`else_node`), so it assumes ownership and node shape invariants established by private AST structures.
- Reordering in `isl_ast_graft_list_merge` is only valid when guards are disjoint; incorrect disjointness reasoning can break execution order.
- Hoisting non-convex guards uses special cases to avoid losing information through simple hulls; simplification changes can weaken guards.
- Like most isl internals, error paths combine ownership transfer and cleanup; new callers need to follow `__isl_take`/`__isl_give` annotations strictly.

## Test/Build Signals
- Build signals include successful compilation of generated list/template support and private AST access.
- Useful tests include guarded statements with `allow_or` enabled/disabled, `allow_else` enabled/disabled, identical guards that should fuse, disjoint guards that may reorder, and nested bounds that should be hoisted.
- Serialization/printing tests should round-trip grafts containing non-universe guards, nontrivial enforced sets, and block/if/for AST nodes.
- AST generation tests should verify that pending guards are fully materialized before returning plain `isl_ast_node` output.
