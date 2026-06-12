# Research: sources/rust/compiler/rustc_data_structures/src/graph/iterate/tests.rs

## Purpose

`graph/iterate/tests.rs` unit-tests generic traversal utilities on small `TestGraph` instances.

## Important APIs/Data Structures

- `diamond_post_order` checks postorder on a diamond graph.
- `is_cyclic` checks cycle detection on cyclic and acyclic graphs.
- `dfs` checks depth-first search reachability order/content.
- `dfs_debug` checks the debug representation of visited nodes.

## Control Flow

The tests build graphs with the shared `TestGraph`, call traversal helpers from `graph` and `iterate`, and assert returned vectors, booleans, or formatted output.

## Dependencies

They depend on `TestGraph`, `post_order_from`, `is_cyclic`, `depth_first_search`, and `DepthFirstSearch` debug formatting.

## Integration Points

Wired through `#[cfg(test)] mod tests` in `iterate/mod.rs`, these tests protect traversal behavior expected by higher-level graph helpers.

## Risks

The exact DFS vector/debug output can be sensitive to successor ordering in `TestGraph`. Tests are intentionally small and do not cover ignored edges or `node_settled` break values in tri-color visitors.

## Test/Build Signals

`cargo test -p rustc_data_structures graph::iterate` or matching rustbuild unit tests should run these cases.
