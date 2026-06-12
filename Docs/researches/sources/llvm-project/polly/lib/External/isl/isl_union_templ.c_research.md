# Research: sources/llvm-project/polly/lib/External/isl/isl_union_templ.c

## Purpose

`isl_union_templ.c` is the shared template for union expression containers. It supplies lifecycle, copy-on-write, parameter alignment, part addition, unary transforms, arithmetic, domain restriction, gist/subtract-domain, coalescing, scaling, equality checks, parameter dropping/renaming, reset-user, list extraction, and other common behaviors for the concrete storage policies defined in `isl_union_single.c` and `isl_union_multi.c`.

## Important APIs and Data Structures

- `FN(UNION,alloc)`, `ZERO`, `copy`, `dup`, `cow`, and `free` implement allocation and reference management.
- `FN(UNION,add_part_generic)` handles adding a part, optional disjointness checks, alignment, and empty-result removal.
- `S(UNION,transform_control)` and `FN(UNION,transform)` drive filtered or full per-part transformations.
- Binary helpers include `FN(UNION,union_add_)`, `FN(UNION,match_bin_op)`, and generated `FN(UNION,add)`.
- Domain helpers include parameter intersection/gist, union-set domain matching, domain-space filters, wrapped-domain/range restriction, subtract-domain, and domain extraction.
- Optional arithmetic/type helpers include `scale_val`, `scale_down_val`, type negation under `HAS_TYPE`, and NaN/equality predicates.

## Control Flow

Most operations start by aligning parameter spaces against a model space or another union. Adding a part aligns both the union and the part, copy-on-writes the union, checks domain invariants supplied by the concrete storage file, finds or reserves the part entry, and either stores the part or combines it with an existing part. Empty parts are skipped or removed.

Transforms use a control block to decide whether to mutate entries in-place or build a new union. Iteration is delegated to storage-specific `foreach_inplace`; the template applies filters, copies parts when needed, calls the part callback, and either writes back or adds to a result union. Binary operations either union-add all parts from the second operand or match parts by space before applying the per-part callback.

Domain operations match each part against a union set by its domain space, optionally transforming the match space for wrapped domains/ranges. Parameter operations only accept `isl_dim_param` because union spaces store parameters at the container level.

## Dependencies

This file depends on `isl_union_macro.h`, `has_single_reference_templ.c`, `opt_type.h`, named-parameter and drop-unused-parameter templates, and many per-part functions such as `copy`, `free`, `ZERO`, `IS_ZERO`, `align_params`, `realign_domain`, `domain`, `intersect_domain`, `gist`, `subtract_domain`, `coalesce`, `scale_val`, and equality/NaN predicates.

## Integration Points

The file is included by concrete union-expression implementations after they define struct layout, lookup, removal, foreach, and domain-disjointness behavior. It is the common engine behind union piecewise/fold/multi expression APIs generated elsewhere in isl.

## Risks

The template is highly sensitive to macro contracts. Concrete implementations must provide lookup and iteration functions with exactly the expected ownership behavior. `transform_inplace` assumes callbacks preserve entry count and spaces unless a new union is being built. Parameter alignment touches every part and can invalidate hashes, so operations that alter spaces must rebuild containers rather than mutate keys in place.

## Test and Build Signals

Build signals include successful instantiation for both single and multi storage policies. Behavioral tests should cover reference sharing, copy-on-write transforms, parameter alignment, adding empty and non-empty parts, union add vs matched add, domain restriction with parameter domains and normal union sets, wrapped-domain/range filtering, scaling by zero/negative/non-rational values, equality/NaN checks, and list extraction.
