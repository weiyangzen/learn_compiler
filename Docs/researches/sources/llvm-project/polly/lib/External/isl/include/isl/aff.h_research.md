# Research: sources/llvm-project/polly/lib/External/isl/include/isl/aff.h

## Purpose
`aff.h` declares isl's public affine-expression API. It covers single affine expressions, piecewise affine expressions, multi affine objects, piecewise multi affine objects, union piecewise affine objects, and conversions between these representations and sets/maps.

## Important APIs/Data Structures
The main opaque types come from `aff_type.h`: `isl_aff`, `isl_pw_aff`, `isl_multi_aff`, `isl_pw_multi_aff`, `isl_union_pw_aff`, `isl_union_pw_multi_aff`, `isl_multi_pw_aff`, and `isl_multi_union_pw_aff`. Important API groups include constructors from spaces, local spaces, values, variables, strings, sets, maps, and union sets; copy/free/get-context accessors; dimension, tuple, id, and parameter manipulation; arithmetic such as add, sub, mul, div, neg, floor, ceil, min, max, mod, scale, and scale-down; domain operations such as intersect, subtract, gist, coalesce, pullback, bind, and project; comparison-set builders such as `*_eq_set`, `*_le_set`, and lexicographic comparisons; printers, dumpers, and string conversion APIs.

## Control Flow
This header has no executable control flow. Its structure progresses from `isl_aff` declarations to `isl_pw_aff`, list helpers, multi-affine macro declarations, `isl_pw_multi_aff`, union piecewise multi-affine APIs, `isl_multi_pw_aff`, union piecewise affine APIs, and multi union piecewise affine APIs. Ownership and overload annotations (`__isl_take`, `__isl_give`, `__isl_keep`, `__isl_overload`, `__isl_export`) define call contracts for implementations and bindings.

## Dependencies
The header includes isl core type headers for spaces, local spaces, printers, ids, sets, lists, multi objects, union sets, values, and points. Many declarations reference types from other public headers, including `isl_space`, `isl_local_space`, `isl_set`, `isl_map`, `isl_union_set`, `isl_union_map`, `isl_val`, `isl_multi_val`, `isl_multi_id`, `isl_point`, and `isl_printer`.

## Integration Points
This is a central public API for polyhedral expression manipulation. It integrates with set/map APIs through domain and graph conversions, with AST generation through access/call expression builders in other headers, with C++ bindings through overload annotations, and with printer/string APIs for diagnostics and serialization.

## Risks
The API is large and ownership-sensitive; misuse of take/give contracts can leak or double-free objects. Dimension-type and tuple-space mismatches are common integration hazards. Piecewise and union APIs can carry empty pieces, NaN expressions, wrapped domains, and parameter alignment requirements that callers need to handle explicitly.

## Test/Build Signals
Compilation of isl users is the immediate signal. Behavioral coverage should exercise string parsing/printing, arithmetic, domain restriction, parameter alignment, conversion to sets/maps, and C++ binding generation for overloaded functions and list/multi macros.
