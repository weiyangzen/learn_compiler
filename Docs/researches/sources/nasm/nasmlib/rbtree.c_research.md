# Research: sources/nasm/nasmlib/rbtree.c

## Purpose
Implements a left-leaning threaded red-black tree with 64-bit keys, supporting insert, search, and ordered traversal.

## Important APIs/Data Structures
Exports `rb_search`, `rb_search_exact`, `rb_insert`, `rb_first`, `rb_last`, `rb_prev`, and `rb_next`. Uses `struct rbtree` node flags for black/red state and threaded predecessor/successor links.

## Control Flow
Search tracks the greatest node less than or equal to the requested key. Insert recursively inserts left or right, updates threads, flips colors, and rotates to maintain left-leaning red-black invariants. Traversal uses threads when present or descends to subtree extrema.

## Dependencies
Depends on `rbtree.h`, `nasmlib.h`, NASM zeroing helpers, and flag definitions such as `RBTREE_NODE_PRED`, `SUCC`, and `BLACK`.

## Integration Points
Reusable ordered map primitive for NASM structures that need predecessor/successor queries without parent pointers.

## Risks
Duplicate keys are allowed but lookup may return different duplicates after later insertions. The caller owns node storage and must not reuse nodes while linked.

## Test/Build Signals
Tests should verify sorted traversal, predecessor/successor threading, duplicate-key enumeration, exact vs floor search, and tree invariants after many insertions.
