# Research: sources/nasm/stdlib/strlcpy.c

## Purpose
`strlcpy.c` supplies a portable fallback for `strlcpy()` when the host C library does not provide it.

## Important APIs/Data Structures
The file conditionally defines `size_t strlcpy(char *dst, const char *src, size_t siz)`. Its only state is local source/destination pointers and remaining buffer count.

## Control Flow
If the destination size is nonzero, the function copies at most `siz - 1` bytes until it reaches a NUL byte or runs out of room. If truncated, it writes a final NUL when possible and walks the rest of the source to compute the full source length. It returns `strlen(src)` semantics regardless of truncation.

## Dependencies
It includes `compiler.h` and depends on `size_t` and normal C string pointer semantics. The implementation is compiled only when `HAVE_STRLCPY` is absent.

## Integration Points
NASM code can use `strlcpy()` consistently for bounded string copies. Callers detect truncation using `return_value >= siz`.

## Risks
The function does not accept overlapping buffers, matching normal string-copy expectations. Callers must pass a valid NUL-terminated source; otherwise the length walk can read beyond valid memory. Macro detection must avoid conflicting with a system `strlcpy()`.

## Test/Build Signals
Signals include correct NUL termination for nonzero sizes, correct no-write behavior for size zero, correct returned source length, truncation detection, and no link conflicts on systems with native `strlcpy`.
