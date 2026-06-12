# Research: sources/llvm-project/polly/lib/External/isl/imath_wrap/wrap.h

## Purpose
`wrap.h` is the namespace-isolation layer for isl's vendored imath copy. It maps upstream imath result constants, integer functions, rational functions, and GMP-compatibility functions to `isl_`-prefixed names.

## Important APIs/Data Structures
The file consists of preprocessor defines guarded by `ISL_IMATH_WRAP`. It remaps status constants such as `MP_OK`, `MP_MEMORY`, and `MP_RANGE`; GMP-compatible APIs such as `impz_add`, `impz_export`, and `impq_get_str`; core integer APIs such as `mp_int_add`, `mp_int_div`, and `mp_int_to_string`; and rational APIs such as `mp_rat_add`, `mp_rat_reduce`, and `mp_rat_to_decimal`.

## Control Flow
There is no runtime flow. Compile-time control is the include guard plus a flat list of macro substitutions. Wrapper `.c` and `.h` files include this header before including upstream imath files.

## Dependencies
`wrap.h` assumes the upstream imath source uses the exact identifiers listed. It does not include other headers itself.

## Integration Points
All files in `imath_wrap` depend on this header to compile a private, prefixed imath instance for isl. It is the key boundary preventing global-symbol conflicts.

## Risks
The mapping is manually maintained. If upstream imath adds exported functions or constants and this header is not updated, isl may leak unprefixed symbols. Macro substitution can also affect any later code in the same preprocessing unit if this header remains active.

## Test/Build Signals
Build success verifies that mapped identifiers exist. Link and symbol-table checks should show `isl_mp_*`, `isl_impz_*`, and `isl_impq_*` names with no unintended unprefixed imath exports.
