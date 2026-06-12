# Research: sources/yasm/libyasm/inttree.h

## Purpose

`inttree.h` declares the interval-tree data structures and operations used by libyasm code that needs fast overlap queries over integer ranges.

## Important APIs/Data Structures

The key structures are `IntervalTreeNode`, `it_recursion_node`, and `IntervalTree`. Nodes store child/parent pointers, caller-owned `data`, normalized `low/high`, subtree `maxHigh`, and red-black color. `IntervalTree` exposes root/nil sentinels plus private enumeration-stack fields. Public functions create, destroy, insert, delete, traverse predecessor/successor, print, and enumerate overlapping intervals.

## Control Flow

Callers allocate a tree with `IT_create()`, insert ranges with `IT_insert()`, optionally keep returned node pointers for later `IT_delete_node()`, and use `IT_enumerate()` to receive every node overlapping a closed query interval through a callback.

## Dependencies

The header is standalone apart from `YASM_LIB_DECL` export handling and the implementation's expectation that allocation and queue helpers are available in the compilation unit.

## Integration Points

`section.c` includes this header for optimizer span indexing. The generic `void *data` payload keeps the tree independent from Yasm bytecode/span internals.

## Risks

The structure fields are visible, so external code can accidentally corrupt red-black or sentinel invariants. The "private" stack fields are only commented as private, not enforced by the type system. Delete requires a valid node from the same tree.

## Test and Build Signals

Compile-time signals include successful inclusion by C files that use `YASM_LIB_DECL`. Runtime signals come from consumers such as section optimization that insert spans, enumerate overlaps, and destroy trees without leaks or assertion failures.
