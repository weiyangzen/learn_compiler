# Research: sources/uclibc-ng/libc/string/generic/memcopy.h

## Purpose
This header customizes shared memory/string implementation machinery for the `generic` backend. It defines macros, thresholds, or helper declarations used by C sources in the listed set so that generic algorithms can run with architecture-specific word-copy or page-copy behavior. As a generic source, it is also the semantic reference for architecture implementations that provide optimized replacements.

## Important APIs/Data Structures
- Local macros/constants: `op_t`, `OPSIZ`, `reg_char`, `MERGE`, `BYTE_COPY_FWD`, `BYTE_COPY_BWD`, `WORD_COPY_FWD`, `WORD_COPY_BWD`, `OP_T_THRES`.
- Preprocessor/assembler helper macros referenced include `BYTE_COPY_FWD`, `OP_T_THRES`, `WORD_COPY_BWD`, `BYTE_COPY_BWD`, `MERGE`, `WORD_COPY_FWD`, `reg_char`, `op_t`, `OPSIZ`.
- Included interfaces: `sys/cdefs.h`, `endian.h`.
- Primary contract: `memcopy` must preserve the corresponding libc ABI and observable behavior.

## Control Flow
- There is no direct runtime entry point in this header. Control flow is injected into includers through macros that align pointers, dispatch to word-copy helpers, merge shifted words for unaligned accesses, or disable generic page-copy behavior for the target.

## Dependencies
- `sys/cdefs.h` include.
- `endian.h` include.
- preprocessor guard `__BYTE_ORDER == __LITTLE_ENDIAN`.
- preprocessor guard `__BYTE_ORDER == __BIG_ENDIAN`.

## Integration Points
- Acts as a portable fallback and behavior reference when an architecture directory does not override the function.
- Integrated by inclusion into listed C sources rather than by producing an object file directly.

## Risks
- Word-at-a-time logic depends on pointer alignment and byte order; mistakes usually surface only on unaligned or endian-specific cases.

## Test/Build Signals
- Source size signal: `149` lines in the listed source file.
- Build signal is successful inclusion by the paired C implementations with macro expansion for all alignment and byte-order cases; runtime confidence comes from the memory/string callers that exercise these macros.
