# Research: sources/sparse/dominate.h

## Purpose

`dominate.h` declares the iterated dominance frontier API used by Sparse flow/SSA code.

## Important APIs/Data Structures

- Forward declarations: `struct entrypoint` and `struct basic_block_list`.
- `idf_compute()` computes the IDF for a set of basic blocks.
- `idf_dump()` prints IDF information for debugging.

## Control Flow

The expected control flow is: ensure dominator information exists for an entrypoint, prepare an alpha block list, call `idf_compute()`, consume/free the resulting IDF list. `idf_dump()` is standalone debug output.

## Dependencies

The header is lightweight and depends only on opaque control-flow types. The implementation needs flowgraph and linearization internals.

## Integration Points

This header is the narrow contract for code placing phi nodes or inspecting dominance frontiers without including the implementation.

## Risks

The API does not document ownership of `idf` or `alpha`; by implementation behavior, `idf_compute()` appends to `*idf` and callers should manage list lifetime. It also assumes `ep->dom_levels` and block dominator metadata are valid.

## Test/Build Signals

Header inclusion should compile with only opaque declarations. Functional tests should validate that `idf_compute()` appends expected blocks and that callers can free the returned ptr-list without leaks or double frees.
