# Research: sources/yasm/libyasm/inttree.c

## Purpose

`inttree.c` implements Yasm's interval tree: a red-black tree augmented with `maxHigh` for efficient overlap enumeration. In this subset it is used by section optimization to find spans affected by a bytecode-size expansion.

## Important APIs/Data Structures

The public API is `IT_create()`, `IT_destroy()`, `IT_insert()`, `IT_delete_node()`, `IT_get_predecessor()`, `IT_get_successor()`, `IT_enumerate()`, and `IT_print()`. Internally it uses `IntervalTreeNode` sentinels for root and nil, red-black color bits, `low/high/maxHigh`, and a reusable `it_recursion_node` stack to make overlap enumeration iterative.

## Control Flow

Creation allocates black root/nil sentinels and the enumeration stack. Insert normalizes low/high, inserts by `low`, fixes `maxHigh` upward, then performs standard red-black recoloring and rotations. Delete splices either the target or successor, fixes `maxHigh`, and invokes red-black delete repair. Enumeration descends through branches whose `maxHigh` can overlap the query range, calls a user callback for overlapping nodes, and uses the explicit stack to revisit eligible right branches.

## Dependencies

The implementation depends on `util.h` allocation helpers, `coretype.h`, `inttree.h`, BSD queue macros via utility headers, and standard C headers. Optional debug modes use `CHECK_INTERVAL_TREE_ASSUMPTIONS`, `DEBUG_ASSERT`, `VERIFY()`, and stderr/abort reporting.

## Integration Points

`section.c` inserts span terms into an `IntervalTree` and calls `IT_enumerate()` when a bytecode expansion may affect all spans crossing that bytecode index. The callback data pointer allows optimizer-specific state without coupling the tree to optimizer structs.

## Risks

The sentinel invariants are delicate: rotations intentionally avoid changing `nil->parent`, and several assertions assume `nil` stays black with `maxHigh` at the minimum value. Some debug checks mix `INT_MIN` and `LONG_MIN`, while node fields are `long`. `Overlap()` takes `int` parameters even though public APIs use `long`, which could truncate very large interval bounds. Enumeration is not reentrant on the same tree because it reuses tree-owned stack state.

## Test and Build Signals

There is no direct interval-tree test in the listed files. Practical signals are successful optimizer-heavy assembly tests, especially jump-size, alignment, and circular-reference cases, plus clean builds with and without platform debug assertions.
