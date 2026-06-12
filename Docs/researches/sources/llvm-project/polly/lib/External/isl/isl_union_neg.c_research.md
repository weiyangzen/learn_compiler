# Research: sources/llvm-project/polly/lib/External/isl/isl_union_neg.c

## Purpose

`isl_union_neg.c` is a macro template that implements negation for a union expression type by applying the corresponding per-part negation function to every stored part.

## Important APIs and Data Structures

- `FN(UNION,neg_entry)` is the per-entry callback.
- `FN(UNION,neg)` is the generated union-level negation API.
- The implementation relies on `FN(PART,neg)` and `FN(UNION,transform_inplace)` provided by the surrounding union template instantiation.

## Control Flow

Negation is a simple transform. `FN(UNION,neg)` calls `FN(UNION,transform_inplace)` with `neg_entry`; the transform either mutates the union in-place when uniquely referenced or builds a transformed copy. Each part is replaced by `FN(PART,neg)(part)`.

## Dependencies

The file includes `isl_union_macro.h` and depends on macro definitions for `UNION`, `PART`, and `FN`. It also depends on the generic union template having defined `transform_inplace` and the part type having a `neg` operation.

## Integration Points

This file is included by union expression instantiations that support additive inverse operations. It plugs into the same transform framework used by other scalar and per-part operations.

## Risks

The template assumes negation preserves the number of entries and their spaces. If a part negation implementation changes spaces or can produce an empty/null part unexpectedly, it can break the `transform_inplace` assumptions. Ownership of each part is transferred into `PART,neg`.

## Test and Build Signals

Build coverage should instantiate the macro for every union type that advertises negation. Functional tests should verify negating empty unions, single-part unions, multi-part unions, and shared-reference unions, including round-tripping `neg(neg(u))` when the part type supports exact equality.
