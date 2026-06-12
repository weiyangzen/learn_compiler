# Research: sources/newlib-cygwin/newlib/libc/machine/arc64/strcat.S

Purpose: Implements ARC64 `strcat` by finding the end of the destination string and appending the source string efficiently.

Important APIs/data structures: Exports `strcat`; `r0` destination/return, `r1` source. Uses the same null-byte detector constants as `memchr`/`strlen`, plus indexed branch tables to store the final partial word.

Control flow: First it runs a strlen-like scan over destination to find the terminating NUL. Then it scans source in wide chunks, storing full chunks until a source NUL is detected. For the final chunk, it stores only through the NUL while preserving destination bytes outside the appended range in the last loaded word.

Dependencies: Includes `<sys/asm.h>` and has ARCH32 and ARCH64/M128 variants.

Integration points: Shares detection strategy with `strlen.S`; built directly by `Makefile.inc`.

Risks: Source and destination must not overlap as the file comment states. Final partial-word masking is complex and can corrupt adjacent bytes if wrong.

Test/build signals: Test empty source, empty destination, long strings crossing chunk boundaries, and final NUL in each byte lane for both ABI modes.
