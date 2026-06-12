# Research: sources/newlib-cygwin/newlib/libc/stdio/nano-vfscanf_local.h

## Purpose
Defines the compact nano scanf private contract: scan flags, conversion classes, shared state, string-only remapping, and helper prototypes.

## Important APIs/Data Structures
Important data structures are `struct _scan_data_t`, flags such as `SHORT`, `LONG`, `SUPPRESS`, `POINTER`, `NOSKIP`, numeric parser flags `SIGNOK`, `NDIGITS`, `DPTOK`, `EXPOK`, `PFXOK`, and conversion types `CT_CHAR`, `CT_CCL`, `CT_STRING`, `CT_INT`, `CT_UINT`, `CT_FLOAT`.

## Control Flow
Compile-time flow enables floating point unless `NO_FLOATING_POINT` is set and rewires locking/refill/ungetc for `STRING_ONLY`. Runtime scanners share one state object with current width, base, assignment count, read count, conversion code, character-class table, and refill/ungetc callbacks.

## Dependencies
Depends on `floatio.h`, math/float limits for float scanning, `va_arg`, private stdio lock macros, and string-only functions when compiled through `nano-svfscanf.c`.

## Integration Points
Shared by `nano-vfscanf.c`, `nano-vfscanf_i.c`, and `nano-vfscanf_float.c`; it is the ABI between the main format loop and type-specific conversion helpers.

## Risks
Incorrect `STRING_ONLY` remapping can make sscanf touch real stream locks or refill routines. Weak `_scanf_float` allows float scanning to be omitted, so the main scanner must treat absent support carefully.

## Test/Build Signals
Build signals include scanner objects with and without floating support. Runtime signals include width limits, assignment suppression, scansets, integer bases, float parsing, and input-vs-match failure return values.
