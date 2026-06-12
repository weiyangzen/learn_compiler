# Research: sources/llvm-project/polly/lib/External/isl/isl_opt_mpa_templ.c

## Purpose
Provides a template helper for computing per-dimension optima as an `isl_multi_pw_aff` for a generated set/map-like object type.

## Important APIs/Data Structures
The key generated helper is `BASE_opt_mpa(TYPE *obj, isl_pw_aff *(*opt)(TYPE *, int))`. It depends on `TYPE.get_space`, `TYPE.copy`, `TYPE.domain`, `TYPE.free`, `isl_multi_pw_aff_alloc`, setters, and explicit-domain support.

Observed local symbols/macros: TYPE, xFN, FN.

## Control Flow
Control flow allocates an `isl_multi_pw_aff` in the object space, loops over output/set dimensions, calls the supplied single-dimension optimum callback on a copy of the object, stores each result, and intersects the resulting explicit domain with the original object domain when the multi supports explicit domains.

## Dependencies
Direct includes or include-time dependencies visible in this file: included by generated ISL template instantiations; no direct include directives in this fragment.

## Integration Points
This fragment integrates optimization queries, such as dim minima/maxima, with the multi piecewise affine representation used by callers that need all coordinate optima at once.

## Risks
Risks include expensive repeated copies of the object, partial results if one dimension optimum fails, and incorrect domain assignment for explicit-domain versus element-domain representations.

## Test/Build Signals
Build signal is successful template instantiation for concrete `BASE` types. Tests should compare generated multi optima with individual per-dimension optima and cover explicit-domain objects.
