# Research: sources/llvm-project/polly/lib/External/isl/isl_aff_private.h

## Purpose

This private header defines internal representations and non-public helper prototypes for isl affine expression families. It covers scalar affine expressions, piecewise affine expressions, piecewise multi-affine expressions, multi-affine template inclusion, list types, stream readers, parameter checks, alignment helpers, substitution helpers, and union piecewise affine list/multi templates.

## Important APIs/Data Structures

- `struct isl_aff` stores a reference count, an `isl_local_space *ls`, and an `isl_vec *v`. The vector contains denominator, constant, and coefficients; if denominator and constant are both zero, the expression represents NaN.
- `struct isl_pw_aff_piece` pairs an `isl_set *set` with an `isl_aff *aff`.
- `struct isl_pw_aff` stores reference count, domain/range `isl_space *dim`, piece count, capacity, and flexible piece array.
- `struct isl_pw_multi_aff_piece` pairs an `isl_set *set` with an `isl_multi_aff *maff`.
- `struct isl_pw_multi_aff` mirrors `isl_pw_aff` for multi-affine payloads.
- Template includes generate list and multi APIs by defining `EL`, `PW`, `BASE`, `DOMBASE`, and `EXPLICIT_DOMAIN`.
- Key helper prototypes include allocation, reset/reordering, normalization, scaling, div expansion/alignment, stream readers, named-parameter checks, matching-parameter checks, substitution, and explicit-domain map intersection.

## Control Flow

The header itself does not execute runtime logic. Its control structure is preprocessor-driven: it defines an element macro, includes generic list or piecewise templates, undefines/redefines macros, then includes the next template layer. This produces typed APIs for affine, piecewise affine, multi-affine, piecewise multi-affine, union piecewise affine, and union piecewise multi-affine objects.

The function prototypes describe the ownership flow used throughout isl: `__isl_take` arguments are consumed, `__isl_give` results transfer ownership, and `__isl_keep` arguments are borrowed. Many implementation files, including affine-to-map conversion and affine hull code, rely on these private declarations.

## Dependencies

- Public headers: `isl/aff.h`, `isl/vec.h`, `isl/mat.h`, `isl/local_space.h`, and `isl/stream.h`.
- Internal headers: `isl_int.h` and `isl_reordering.h`.
- Generic templates: `isl_list_templ.h`, `isl_pw_templ.h`, and `isl_multi_templ.h`.
- Types declared elsewhere, including `isl_space`, `isl_set`, `isl_map`, `isl_basic_set`, `isl_basic_map`, `isl_reordering`, and `isl_union_set`.

## Integration Points

This header is the private contract between affine expression implementation files. `isl_aff_map.c` depends on the exact vector layout of `struct isl_aff`. Template-based files depend on the macro-generated APIs declared here, such as `isl_multi_aff`, `isl_multi_pw_aff`, `isl_union_pw_aff`, and `isl_union_pw_multi_aff` helpers. Stream parsing and printing layers use the reader declarations to deserialize affine containers.

## Risks

- The private vector layout is a global invariant. Any change to denominator, constant, or coefficient ordering requires coordinated updates across map conversion, normalization, arithmetic, and printing code.
- Template inclusion order and macro hygiene are fragile; a missing `#undef` or wrong macro value can generate incompatible declarations.
- Flexible-array style piece storage requires allocation helpers to size objects correctly.
- NaN encoding is implicit in the first two vector elements, so code that blindly manipulates constants or denominators can accidentally create or destroy NaN.

## Test/Build Signals

- The primary build signal is successful compilation of all affine, piecewise, multi, and union template instantiations that include this header.
- ABI/API checks should confirm private declarations match implementation signatures.
- Behavioral tests should indirectly cover allocation, copy/free, normalization, parameter alignment, stream reading, substitution, and conversions that rely on `struct isl_aff` layout.
