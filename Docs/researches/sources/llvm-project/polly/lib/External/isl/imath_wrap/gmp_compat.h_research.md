# Research: sources/llvm-project/polly/lib/External/isl/imath_wrap/gmp_compat.h

## Purpose
`gmp_compat.h` is a wrapper header that exposes imath's GMP-compatibility declarations with isl-prefixed symbol names.

## Important APIs/Data Structures
The file itself defines no declarations. It includes `wrap.h` and then includes `../imath/gmp_compat.h`, causing the declarations in the upstream header to be macro-renamed.

## Control Flow
There is no runtime control flow. Preprocessor ordering is the key behavior: symbol-renaming macros must be active before the upstream header is parsed.

## Dependencies
It depends on `wrap.h` and `../imath/gmp_compat.h`. Consumers indirectly depend on the upstream header's declarations and types.

## Integration Points
This is the public include adapter for code that needs the vendored, namespaced GMP-compatible imath API inside isl.

## Risks
Macro renaming can surprise code that includes this header near other imath headers. Include order matters, and any missing macro in `wrap.h` can expose inconsistent names.

## Test/Build Signals
Successful consumers compile against `isl_impz_*` and `isl_impq_*` declarations produced by macro substitution. Preprocessor output or symbol references can confirm the expected names.
