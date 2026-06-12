# Research: sources/llvm-project/polly/lib/External/isl/isl_tarjan.h

## Purpose

`isl_tarjan.h` declares the small internal interface used to compute strongly connected components with Tarjan's algorithm. It exposes the graph/node state containers and three lifecycle/entry-point functions for decomposing a caller-defined directed graph.

The header is intentionally generic: callers provide only a node count and a `follows(i, j, user)` predicate that decides whether there is an edge from node `i` to node `j`. The implementation records components in a compact integer order buffer.

## Important APIs/Data Structures

- `struct isl_tarjan_node` stores per-node traversal state:
  - `index`: discovery order, initialized to `-1` for unvisited nodes.
  - `min_index`: low-link value identifying the root index of the current component.
  - `on_stack`: whether the node is still on the Tarjan stack.
- `struct isl_tarjan_graph` stores traversal-wide state:
  - `len`: number of nodes.
  - `node`: array of `isl_tarjan_node` entries.
  - `stack` and `sp`: active Tarjan stack and stack pointer.
  - `index`: next discovery index.
  - `order` and `op`: component output sequence and write position. Components are represented as node ids followed by `-1` separators.
- `isl_tarjan_graph_init(ctx, len, follows, user)` computes all SCCs.
- `isl_tarjan_graph_component(ctx, len, node, follows, user)` computes only the SCC containing `node` plus SCCs reachable through the `follows` relation from that SCC.
- `isl_tarjan_graph_free(g)` releases the graph and returns `NULL`.

The header uses `isl_ctx`, `isl_bool`, and the isl allocation/error conventions, but it does not include their declarations itself. It relies on users including it in a translation unit where those isl types are already visible, as `isl_tarjan.c` does through `<isl/ctx.h>`.

## Control Flow

The header itself has no executable control flow. Its declared interface implies this flow:

1. Allocate and initialize graph state with a context and node count.
2. Traverse nodes by querying the caller-provided `follows` callback.
3. Store SCC membership in `g->order`, separating components with `-1`.
4. Release arrays and graph state through `isl_tarjan_graph_free`.

## Dependencies

- Depends on isl core types: `isl_ctx` for allocation context and `isl_bool` for callback return values.
- The callback contract is part of the public declaration: `follows` returns true, false, or error for a pair of integer node ids.
- Memory management follows standard isl style but uses plain `free` in the implementation for allocated arrays.

## Integration Points

- Included by `isl_tarjan.c`, which provides the implementation.
- Intended for other isl internals that need SCC ordering without embedding graph storage policy.
- The `order` buffer format is the main data handoff: consumers must iterate until `g->op`, treating `-1` as a component boundary.

## Risks

- The header exposes internal struct layouts, so consumers can read or modify traversal internals directly. Misusing `sp`, `op`, `index`, or node fields can corrupt traversal results.
- `order` capacity is fixed at `2 * len` in the implementation. Consumers must rely on `op` and separators, not assume extra capacity or null termination.
- The header lacks explicit includes/forward declarations for `isl_ctx` and `isl_bool`, making include order important.
- `len` and node ids are `int`; invalid negative lengths or out-of-range start nodes are not guarded at the interface level.

## Test/Build Signals

- Build signal: any translation unit including this header must already know `isl_ctx` and `isl_bool`.
- Functional tests should cover empty graphs, singleton graphs, acyclic graphs, cycles, disconnected SCCs, and callback error propagation.
- Output validation should confirm that each component is separated by `-1` and that SCC dependency ordering matches the implementation contract: if component `a` follows component `b`, `a` appears after `b`.
