# Research: sources/llvm-project/polly/lib/External/isl/isl_reordering.c

## Purpose
Implements `isl_reordering`, a reference-counted mapping from source dimensions to destination dimensions for parameter alignment and tuple/domain reshaping.

## Important APIs and Data Structures
Provides allocation, copy/dup/cow/free, context/space accessors, `isl_parameter_alignment_reordering`, `isl_reordering_unbind_params_insert_domain`, `isl_reordering_extend`, `isl_reordering_extend_space`, and dump support. The data structure stores `src_len`, `dst_len`, destination `space`, and flexible `pos[]` mapping.

## Control Flow
Allocation sizes the flexible mapping array and initializes positions. Alignment builders inspect source and destination spaces to map matching parameters or tuple ids. Extension grows destination space/mapping capacity while preserving existing positions. Copy-on-write protects shared reorderings before mutation.

## Dependencies
Includes private context and space headers, public id APIs, and `isl_reordering.h`. Local file signals: 354 lines; includes `isl_ctx_private.h`, `isl/id.h`, `isl_space_private.h`, `isl_reordering.h`; defines none declared directly.

## Integration Points
Used by alignment templates and operations that need to reorder parameters or insert unbound tuple dimensions consistently.

## Risks
Position arrays are compact and easy to overrun if `src_len`/`dst_len` are wrong. Parameter matching by id must handle missing or duplicate ids carefully.

## Test and Build Signals
Tests should align spaces with identical, reordered, missing, and extra parameters and inspect resulting `pos` mappings through downstream transformations.
