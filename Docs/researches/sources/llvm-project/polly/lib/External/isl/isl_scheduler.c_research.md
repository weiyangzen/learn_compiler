# Research: sources/llvm-project/polly/lib/External/isl/isl_scheduler.c

## Purpose

`isl_scheduler.c` implements isl's affine scheduler. It transforms `isl_schedule_constraints` into an internal dependence graph, solves LP/ILP problems to construct schedule rows, updates dependences as rows carry them, decomposes graphs into SCCs/WCCs when needed, and finally returns an `isl_schedule`. The algorithm is inspired by Pluto/Bondhugula-style scheduling with support for Feautrier scheduling, proximity minimization, coincidence constraints, conditional validity, domain compression, and component clustering.

## Important APIs and Data Structures

The file implements the public entry points:

- `isl_schedule_constraints_compute_schedule`
- `isl_union_set_compute_schedule`

It also implements scheduler-internal APIs declared in `isl_scheduler.h`, including graph initialization/freeing, SCC detection/extraction, subgraph extraction, max-variable computation, WCC band computation, finish-band integration, edge predicates, and partial schedule extraction.

Important structures are defined in `isl_scheduler.h` and manipulated here:

- `isl_sched_graph`: nodes, edges, edge/node hash tables, coefficient caches, LP problem, SCC state, current band state, and clustering weight state.
- `isl_sched_node`: domain space, optional compression, schedule matrix/map, independence basis, LP offsets, SCC/cluster metadata, coincidence flags, size/coefficient bounds.
- `isl_sched_edge`: dependence map, tagged conditional data, edge type bitset, LP inequality range, clustering flags.

Local helper structures include extraction data for edges, carry-LP data, lineality exploitation data, and LP constraint-counting state.

## Control Flow

The top-level flow in `isl_schedule_constraints_compute_schedule` is:

1. Align schedule-constraint parameters.
2. Return a domain-only schedule for an empty domain.
3. Initialize an `isl_sched_graph` from the constraints.
4. Build a root `isl_schedule_node` from the domain.
5. Call `compute_schedule` to insert schedule structure.
6. Extract the final `isl_schedule`, free graph and constraints, and return.

`isl_sched_graph_init` builds the graph in two phases. It computes domain counts and row capacity, extracts one scheduler node per domain set, optionally compresses domains with affine equalities, initializes node lookup tables, counts edge capacities by type, initializes edge hash tables, and extracts dependence edges from all constraint types. Edge extraction gists maps by context, handles tagged condition/conditional-validity maps, intersects compressed nodes with compression hulls, merges identical edge maps across types, and fills type-specific hash tables.

Scheduling proceeds through `compute_schedule`. Depending on options, it detects SCCs or WCCs. Multiple components are scheduled separately with sequence or set nodes. A connected component is handled by `compute_schedule_wcc`, which computes SCCs, max variables, optionally invokes Feautrier scheduling, schedules the whole component, or delegates to clustering.

The core band builder is `isl_schedule_node_compute_wcc_band`. It sorts SCCs, clears local condition edges, builds LP problems with `setup_lp`, solves non-trivial lexicographic minima with `solve_lp`, appends schedule rows with `update_schedule`, checks conditional validity, and may reset/recompute a band with additional local condition edges. Coincidence constraints can be temporarily enforced and then relaxed if impossible.

`isl_schedule_node_compute_finish_band` decides what to do after a band attempt: insert the current band and recurse, split between SCCs on conflict, decompose by components, carry coincidence/validity dependences, sort statements, or finalize. `insert_current_band` converts schedule matrices into a union partial schedule and marks coincidence/permutability on the inserted band node.

## Dependencies

The file depends on many isl internals:

- Context, map, space, affine, set, union-set, matrix, vector, tabulation, dimension-map, morph, ILP, value, options, sorting, Tarjan, and schedule constraints/node APIs.
- Internal scheduler clustering through `isl_scheduler_clustering.h`.
- `isl_tab_basic_set_non_trivial_lexmin`, `isl_tab_lexmin`, and coefficient dual construction for LP solving.

It uses isl's ownership annotations and private representations such as `isl_basic_set` internals when allocating constraints directly.

## Integration Points

`isl_schedule_constraints_compute_schedule` is the main external integration point from schedule constraints to schedule tree. `isl_union_set_compute_schedule` is a backward-compatible wrapper that creates constraints from domain, validity, and proximity maps.

The scheduler integrates with clustering through `isl_schedule_node_compute_wcc_clustering`, with schedule-tree construction through `isl_schedule_node_*` insertion/navigation functions, and with Tarjan SCC detection for graph decomposition. Domain compression integrates with isl morph APIs, while dependence-distance constraints integrate with coefficient-set and LP infrastructure.

Conditional validity integrates through tagged condition/validity maps. As schedule rows are added, `update_edges` removes already-carried dependences and may turn adjacent conditional validity into unconditional validity when conditions become relevant.

## Risks

The highest-risk area is LP variable layout. Schedule coefficients are represented as differences of non-negative variables, and offsets are computed manually for constants, parameters, variable coefficients, distance bounds, and carry variables. Any mismatch between setup, constraint mapping, and solution extraction can produce invalid schedules.

Compressed domains are another risk. Nodes may schedule in compressed space while maps and final schedules are expected in original space. The code must consistently apply compression/decompression to domains, dependences, coefficient computations, and extracted schedules.

Conditional validity is subtle. The scheduler permits conditional validity violations inside a tilable band only when no adjacent non-local condition dependence is active. The local-edge recomputation loop must terminate and preserve correctness.

Graph mutation is delicate. Edges remain in arrays even when removed from hash tables, subgraphs share some node metadata with roots, and schedules cache `sched_map` values that must be invalidated after schedule rows change.

Option interactions add risk: schedule algorithm selection, parametric scheduling, coalescing treatment, max coefficient/constant bounds, split-scaled handling, maximize-band-depth, maximize-coincidence, serialize-SCCs, whole-component scheduling, outer coincidence, and Feautrier fallback can all alter control flow.

## Test and Build Signals

Build signals include successful compilation of scheduler internals against private isl APIs and absence of link errors for exported schedule functions. Because the file uses private structure fields and many static helpers, ABI or internal-layout drift would fail at compile time.

Runtime signals should cover validity preservation, proximity minimization, SCC/WCC decomposition, sequence/set insertion, band permutability/coincidence, conditional validity, compressed domains, parametric schedules, Feautrier mode, coalescing options, coefficient bounds, and empty-domain behavior. Memory and leak tests are especially valuable because graph/subgraph ownership and cached maps are complex.
