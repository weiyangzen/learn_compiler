# Research: sources/llvm-project/polly/lib/External/isl/isl_ast_codegen.c

## Purpose
`isl_ast_codegen.c` is the main isl AST generation engine. It lowers inverse schedules, schedule maps, and schedule trees into `isl_ast_node` trees by recursively building loop levels, leaf call nodes, guard nodes, mark nodes, and blocks. The implementation is responsible for preserving schedule order, deriving loop bounds, handling AST build options such as atomic/separate/unroll, exploiting strided schedules, and integrating user callbacks stored in `isl_ast_build`.

## Important APIs/Data Structures
- Public entry points `isl_ast_build_node_from_schedule_map`, legacy `isl_ast_build_ast_from_schedule`, and `isl_ast_build_node_from_schedule` return an `isl_ast_node *` from a union-map schedule or schedule tree.
- `generate_code`, `generate_code_in_space`, `generate_next_level`, and `generate_inner_level` form the recursive generation core over inverse schedules named `executed`.
- `create_node`, `create_node_scaled`, `refine_degenerate`, `refine_generic`, and `set_for_node_expressions` construct and complete loop `isl_ast_node_for` nodes.
- `struct isl_generate_domain_data`, `struct isl_generate_code_data`, `struct isl_codegen_domains`, `struct isl_set_map_pair`, and smaller callback data structs carry state through isl iteration callbacks.
- Graft APIs from `isl_ast_graft_private.h` are used as the intermediate representation: generated subtrees retain pending `guard` constraints and `enforced` constraints until they can be hoisted, simplified, or materialized as `if` nodes.

## Control Flow
- Schedule-map generation starts in `isl_ast_build_node_from_schedule_map`, coalesces/removes redundancies, reverses the schedule into `executed`, calls `generate_code`, and converts the final graft list through `isl_ast_node_from_graft_list`.
- Schedule-tree generation starts in `isl_ast_build_node_from_schedule`, checks for a root domain node, builds an initial zero-dimensional schedule domain in `build_ast_from_domain`, then dispatches through `build_ast_from_schedule_node`.
- `generate_next_level` terminates on empty schedules, delegates to `generate_inner_level` once all dimensions have been generated, or splits multi-map schedules into ordered components using Tarjan SCCs in `generate_components`.
- At each loop level, domains are split by option domains and separation classes in `compute_domains`, ordered by `generate_parallel_domains`/`generate_sorted_domains`, then passed to `add_node` and `create_node`.
- `create_node_scaled` detects degenerate or eliminated levels using loop bounds in `isl_ast_build`, recursively generates children, hoists guards/enforced constraints from child grafts, inserts a `for` node when needed, and refines its init/condition/increment.
- Schedule-tree nodes have dedicated handlers: leaves call `generate_inner_level`, bands extend the inverse schedule with partial schedules, context/guard nodes restrict generated constraints, filter/expansion/extension nodes transform `executed`, mark nodes wrap the result, and sequence/set nodes concatenate child lists.

## Dependencies
- Relies heavily on isl set/map primitives from `<isl/set.h>`, `<isl/union_map.h>`, `<isl/schedule_node.h>`, `<isl/aff.h>`, `<isl/constraint.h>`, and related headers.
- Uses internal helpers from `isl_ast_private.h`, `isl_ast_build_expr.h`, `isl_ast_build_private.h`, and `isl_ast_graft_private.h`.
- Uses `isl_sort.h` and `isl_tarjan.h` for stable ordering and component analysis.
- Reads global codegen behavior from isl options such as atomic upper bounds, stride scaling, nested-bound exploitation, separation bounds, group-coscheduled, and `allow_or`/`allow_else` indirectly through graft materialization.

## Integration Points
- Produces the AST consumed by isl printers and by Polly's bundled isl clients through the public AST build API.
- Invokes user callbacks stored on `isl_ast_build`: `create_leaf`, `at_each_domain`, `before_each_for`, `after_each_for`, `before_each_mark`, and `after_each_mark`.
- Integrates with `isl_ast_graft.c` for guard hoisting, guard insertion, graft fusion, unembedding from nested code generation, and final AST node extraction.
- Integrates with `isl_ast_build` state for generated/pending constraints, iterator ids, loop options, schedule node context, stride information, isolated domains, and internal-to-input schedule mappings.

## Risks
- Memory ownership is dense and follows isl `__isl_take`/`__isl_give` conventions; missed frees or reuse after transfer are a primary maintenance risk.
- Correctness depends on subtle polyhedral simplification choices: coalescing while preserving locals, eliminating divs, using simple hulls, and distinguishing explicit from implicit bounds can change generated guards or loop bounds.
- Schedule-tree handlers reject some parameter-introducing band/filter/guard/expansion cases; weakening these checks can silently produce invalid ASTs.
- Shifted-stride detection and unrolling heuristics are complex and intentionally conservative; changes can affect loop shape and ordering even when semantic execution remains valid.
- Guard hoisting must avoid removing conditions that are only implied by child branches, otherwise generated code can execute statements outside their domains.

## Test/Build Signals
- Successful build requires this file to compile with the bundled isl private headers and generated templates.
- Functional signals are AST generation tests over schedule maps and schedule trees, especially cases with guards, context nodes, marks, filters, extensions, multi-domain ordering, stride scaling, unroll/atomic/separate options, and degenerate loops.
- Regression tests should compare printed ASTs or semantic coverage for schedules with disjunctive domains, nested bounds, non-single-valued inverse schedules, shifted strides, and schedule-tree isolation.
- Error-path tests should cover invalid schedule-tree nodes that introduce parameters or drop statement instances.
