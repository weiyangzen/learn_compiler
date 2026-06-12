# Research: sources/uclibc-ng/libc/string/cris/memcopy.h

## Purpose
This header customizes shared memory/string implementation machinery for the `cris` backend. It defines macros, thresholds, or helper declarations used by C sources in the listed set so that generic algorithms can run with architecture-specific word-copy or page-copy behavior.

## Important APIs/Data Structures
- Local macros/constants: `OP_T_THRES`, `WORD_COPY_FWD`, `WORD_COPY_BWD`.
- Preprocessor/assembler helper macros referenced include `OP_T_THRES`, `WORD_COPY_BWD`, `WORD_COPY_FWD`, `OPSIZ`.
- Included interfaces: `../generic/memcopy.h`.
- Primary contract: `memcopy` must preserve the corresponding libc ABI and observable behavior.

## Control Flow
- There is no direct runtime entry point in this header. Control flow is injected into includers through macros that align pointers, dispatch to word-copy helpers, merge shifted words for unaligned accesses, or disable generic page-copy behavior for the target.

## Dependencies
- `../generic/memcopy.h` include.

## Integration Points
- Overrides or augments the generic implementation when uClibc-ng is configured for `cris`.
- Integrated by inclusion into listed C sources rather than by producing an object file directly.

## Risks
- Word-at-a-time logic depends on pointer alignment and byte order; mistakes usually surface only on unaligned or endian-specific cases.

## Test/Build Signals
- Source size signal: `61` lines in the listed source file.
- Build signal is successful inclusion by the paired C implementations with macro expansion for all alignment and byte-order cases; runtime confidence comes from the memory/string callers that exercise these macros.
