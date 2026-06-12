# Research: sources/llvm-project/polly/lib/External/isl/isl_ast_graft_private.h

## Purpose
`isl_ast_graft_private.h` declares the private graft representation and helper APIs used by isl AST code generation. It documents the key invariant that a graft is an AST node plus polyhedral metadata: pending guards that ancestors must enforce and constraints already enforced by generated loops.

## Important APIs/Data Structures
- `struct isl_ast_graft` has a reference count, an `isl_ast_node *node`, an `isl_set *guard`, and an `isl_basic_set *enforced`.
- `ISL_DECLARE_LIST(ast_graft)` and the subsequent list template setup define `isl_ast_graft_list`.
- Allocation and conversion declarations include `isl_ast_graft_alloc`, `isl_ast_graft_alloc_from_children`, `isl_ast_graft_alloc_domain`, `isl_ast_node_from_graft_list`, and `isl_ast_graft_free`.
- Mutation declarations include `isl_ast_graft_insert_for`, `isl_ast_graft_insert_mark`, `isl_ast_graft_add_guard`, and `isl_ast_graft_enforce`.
- List-level operations include fusion, merge, grouping/sorting by guard, unembedding, preimage mapping, pending guard insertion, shared enforced extraction, hoistable guard extraction, guard gisting, printing, and stream reading.

## Control Flow
- Codegen allocates leaf/domain grafts, recursively returns graft lists from nested levels, then uses this API to fuse children into parent grafts.
- Guard flow is explicit: `add_guard` records constraints to enforce later, `extract_hoistable_guard` moves common constraints outward, `gist_guards` simplifies children, and `insert_pending_guard_nodes` materializes `if` nodes.
- Enforced-constraint flow is similarly explicit: loop construction calls `enforce`, parent construction calls `extract_shared_enforced`, and embedding/preimage helpers rewrite constraints across schedule-space transformations.

## Dependencies
- Public isl headers provide `isl_ast_node`, `isl_ast_build`, `isl_set`, `isl_basic_set`, `isl_multi_aff`, printer, stream, and list machinery.
- This header depends on private template conventions used throughout isl (`isl_list_templ.h` after defining `EL`).
- Implemented by `isl_ast_graft.c` and consumed primarily by `isl_ast_codegen.c`.

## Integration Points
- Serves as the private contract between AST code generation and graft implementation.
- Allows `isl_ast_codegen.c` to reason about guards/enforced constraints without exposing grafts through the public isl AST API.
- The printer/stream declarations let diagnostics or tests inspect grafts before they are lowered to plain AST nodes.

## Risks
- The struct is exposed to private consumers, so code can mutate `node`, `guard`, and `enforced` directly; invariants rely on discipline rather than encapsulation.
- `guard` must not contain unknown divs because it may become an `if` condition; callers that add arbitrary sets can violate this expectation.
- `enforced` is restricted to constraints on outer loop iterators; adding current or inner iterator constraints can make hoisting and gist operations unsound.
- Template-generated list APIs depend on macro state, so include order and `EL` definitions matter.

## Test/Build Signals
- Compilation verifies that list declarations and implementation templates agree on the `ast_graft` element type.
- AST generation tests should indirectly validate the header contract by exercising guard hoisting, enforced extraction, unembedding, and preimage transformations.
- Debug/serialization tests can use the declared printer and stream reader to expose malformed graft state.
