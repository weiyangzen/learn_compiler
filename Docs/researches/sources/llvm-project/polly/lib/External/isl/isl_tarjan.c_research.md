# Research: sources/llvm-project/polly/lib/External/isl/isl_tarjan.c

## Purpose

`isl_tarjan.c` implements Tarjan's strongly connected component algorithm for isl internals. It provides a generic graph decomposition utility where graph edges are not stored explicitly; instead, a callback answers whether node `i` follows node `j`.

The result is an `isl_tarjan_graph` whose `order` array contains SCC node ids separated by `-1`. For full decomposition, SCCs are ordered so that if SCC `a` contains a node following a node in SCC `b`, then `a` appears after `b`.

## Important APIs/Data Structures

- `isl_tarjan_graph_free(g)` frees `node`, `stack`, `order`, and the graph wrapper.
- `isl_tarjan_graph_alloc(ctx, len)` allocates and initializes graph state:
  - `node[i].index = -1` marks every node as unvisited.
  - `stack` is sized to `len`.
  - `order` is sized to `2 * len`, enough for every node plus one separator per singleton component.
  - `sp`, `index`, and `op` start at zero.
- `isl_tarjan_components(g, i, follows, user)` is the recursive Tarjan DFS.
- `isl_tarjan_graph_init(ctx, len, follows, user)` visits every unvisited node from high index to low index.
- `isl_tarjan_graph_component(ctx, len, node, follows, user)` runs the recursive traversal from a single requested start node.

The file uses isl allocation helpers (`isl_calloc_type`, `isl_alloc_array`) and returns `NULL` on allocation or callback errors.

## Control Flow

The core traversal in `isl_tarjan_components` follows standard Tarjan mechanics:

1. Assign `index` and `min_index` to node `i`, mark it `on_stack`, and push it.
2. Scan all possible target nodes `j` in descending order.
3. Skip self edges and skip already resolved or irrelevant nodes where the existing index cannot lower `i`'s low-link value.
4. Query `follows(i, j, user)`.
5. On an unvisited followed node, recurse and then fold `j.min_index` into `i.min_index`.
6. On a followed node still on the stack, fold `j.index` into `i.min_index`.
7. If `i` is not the root of an SCC, return.
8. Pop stack entries through `i`, append each node to `order`, then append `-1`.

`isl_tarjan_graph_init` allocates state and repeats the recursive traversal for all nodes. `isl_tarjan_graph_component` allocates state and calls the recursive traversal only for the requested start node.

## Dependencies

- Includes `<stdlib.h>` for `free`.
- Includes `<isl/ctx.h>` for isl context, boolean/status types, and allocation helpers.
- Includes `<isl_tarjan.h>` for struct and API declarations.
- Depends on caller-provided `follows` to define graph edges and to signal errors with a negative `isl_bool`.

## Integration Points

- The generic callback makes this module reusable by analyses that can compute graph reachability on demand.
- Callers consume `g->order` and `g->op` after successful initialization; components are delimited by `-1`.
- `isl_tarjan_graph_component` is useful when a caller only needs the dependency closure below one node's SCC rather than all SCCs.
- Error handling follows isl convention: failing allocations or callback errors free partially built graph state and return `NULL`.

## Risks

- `isl_tarjan_components` is recursive. Very large graphs can exhaust the C call stack.
- The `follows` callback is evaluated for many pairs, so dense or expensive callback logic can make runtime quadratic or worse in practice.
- `isl_tarjan_graph_component` does not validate that `node` is within `[0, len)`, so invalid callers can index outside the allocated arrays.
- The recursive call return value is not explicitly checked in `isl_tarjan_components`; if a recursive callback error occurs, traversal state can continue unless the error manifests through later state. This is a subtle area to audit before changing callback behavior.
- `len` is an `int` and allocation sizes derive from it, including `2 * len` for `order`; invalid negative or overflowing lengths would be unsafe if passed by a caller.

## Test/Build Signals

- Build signal: this file should compile with isl's internal include paths so `<isl_tarjan.h>` resolves and `isl_calloc_type`/`isl_alloc_array` are available from `<isl/ctx.h>`.
- Unit-style tests should assert SCC grouping and order for:
  - no nodes and one node,
  - a simple cycle,
  - multiple disconnected components,
  - a DAG with cross-component dependencies,
  - a `follows` callback returning error.
- Tests for `isl_tarjan_graph_component` should confirm it only records the start component and followed components, with the start component last in `order`.
