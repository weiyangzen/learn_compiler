# Research: sources/llvm-project/polly/lib/External/isl/isl_transitive_closure.c

## Purpose
This file implements transitive closure, positive powers, and reaching path length computations for `isl_map` and `isl_union_map`. It provides exact results when possible and overapproximations otherwise, tracking exactness through `isl_bool *exact`.

## Important APIs/Data Structures
Public entry points include `isl_map_is_transitively_closed`, `isl_union_map_is_transitively_closed`, `isl_map_power`, `isl_map_reaching_path_lengths`, `isl_map_transitive_closure`, `isl_union_map_transitive_closure`, and `isl_union_map_power`. Internal structures include extended path maps with an extra length coordinate, `isl_tc_follows_data`, Floyd-Warshall grids of `isl_map ***`, Tarjan SCC graphs, and helper matrices of step vectors.

## Control Flow
The implementation normalizes maps with div computation and coalescing, checks for already-closed relations, and otherwise constructs path overapproximations. It splits work through SCC analysis, partitioned Floyd-Warshall, incremental closure attempts, and a box-closure fallback selected by options. Union maps are decomposed into basic maps, processed similarly, then reassembled.

## Dependencies
It uses many private isl headers: context, map, space, LP, matrix/vector, options, and Tarjan internals. It also relies on `isl_seq`, `isl_basic_map`, `isl_basic_set`, `isl_mat`, LP solving, and generated `isl_power_templ.c`.

## Integration Points
This is core library code consumed by higher-level dependence, scheduling, and relation-analysis APIs. It integrates with options via `ctx->opt->closure` and with generated power APIs through the included template instantiations.

## Risks
The algorithms are complex and mix exactness proofs with safe overapproximations. Incorrect purity classification, length-coordinate handling, SCC ordering, or projection can silently widen or underapproximate closures. Error cleanup is intricate due to many owned isl objects.

## Test/Build Signals
Build success requires private isl internals. Runtime signals come from API callers and test suites checking exactness flags, closure subset properties, power relations, and union-map behavior.
