# Research: sources/newlib-cygwin/newlib/libc/include/ssp/ssp.h

## Purpose
This header provides the shared machinery for Newlib's stack-smashing and fortified object-size checks.

## Important APIs/data structures
It defines `__ssp_real`, `__ssp_inline`, object-size helpers `__ssp_bos`, `__ssp_bos0`, `__ssp_bos_known`, check macro `__ssp_check`, redirect helpers `__ssp_decl`, `__ssp_redirect_raw`, `__ssp_redirect`, `__ssp_redirect0`, overlap test `__ssp_overlap`, and failure functions `__stack_chk_fail` and `__chk_fail`.

## Control flow
`__SSP_FORTIFY_LEVEL` controls whether wrappers call original symbols directly, use static object size, or use dynamic object size for stronger checking. Redirect macros emit inline wrappers that validate buffers before forwarding to real implementations.

## Dependencies
It includes `<sys/cdefs.h>` and depends on compiler builtins such as `__builtin_object_size` and `__builtin_dynamic_object_size`.

## Integration points
All `ssp/*.h` fortified wrappers include this file. Public headers such as `stdio.h`, `stdlib.h`, `string.h`, `strings.h`, `unistd.h`, and wide-character headers include the relevant SSP header when fortify is enabled.

## Risks
Incorrect object-size checks can cause false aborts or missed overflows. Symbol redirection must match libc implementation names and assembly aliases exactly.

## Test/build signals
Fortify tests should compile at multiple `__SSP_FORTIFY_LEVEL` values, verify safe calls pass, and verify oversized constant buffers call `__chk_fail`.
