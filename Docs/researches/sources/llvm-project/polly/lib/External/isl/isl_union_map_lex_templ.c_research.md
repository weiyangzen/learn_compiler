# Research: sources/llvm-project/polly/lib/External/isl/isl_union_map_lex_templ.c

## Purpose

`isl_union_map_lex_templ.c` is a small macro template that instantiates lexicographic order-at helpers for `isl_union_map` and `isl_multi_union_pw_aff`. It is included multiple times by `isl_union_map.c` with `ORDER` set to `le`, `lt`, `ge`, and `gt`.

## Important APIs and Data Structures

- Macro helpers `xFN` and `FN` concatenate token fragments into the exported function names.
- The generated function is `isl_union_map_lex${ORDER}_at_multi_union_pw_aff()`.
- The generated function delegates to `isl_union_map_order_at_multi_union_pw_aff()` and passes the matching `isl_multi_pw_aff_lex${ORDER}_map` callback.

## Control Flow

The generated wrapper receives a union map and a multi-union piecewise affine expression. It does no local matching or filtering. Instead, it forwards both owned inputs to the shared order-at implementation in `isl_union_map.c`, along with the concrete lexicographic comparison builder selected by `ORDER`.

## Dependencies

This file depends on the including compilation unit to define `ORDER`, include the declarations for `isl_union_map_order_at_multi_union_pw_aff()`, and make the `isl_multi_pw_aff_lex*_map()` callbacks visible. It also assumes isl ownership annotations and union-map naming conventions from the surrounding source.

## Integration Points

The template is integrated directly into `isl_union_map.c` four times. It turns one generic implementation into the public `le`, `lt`, `ge`, and `gt` variants without duplicating the order-at algorithm.

## Risks

The main risk is macro context. If `ORDER` is missing or if a corresponding `isl_multi_pw_aff_lex${ORDER}_map` function is unavailable, compilation fails or generates an invalid symbol. Because the wrapper transfers ownership directly to the shared implementation, any change in the callee's ownership contract would affect all generated variants.

## Test and Build Signals

Build coverage should confirm all four inclusions compile and export the expected symbols. Functional tests should compare the generated lex-at APIs against equivalent explicit intersections for less-than, less-or-equal, greater-than, and greater-or-equal cases, including multi-space union maps and multi-union affine expressions with explicit domains.
