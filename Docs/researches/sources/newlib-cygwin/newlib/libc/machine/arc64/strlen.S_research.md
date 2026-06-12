# Research: sources/newlib-cygwin/newlib/libc/machine/arc64/strlen.S

Purpose: Implements ARC64 `strlen` using wide null-byte detection.

Important APIs/data structures: Exports `strlen`; `r0` input string and returned length. Uses `NULL_32DT_1` and high-bit masks to detect zero bytes in loaded words.

Control flow: ARCH32 scans four 4-byte chunks per loop; ARCH64 scans four 8-byte chunks or M128 pairs. When a NUL is detected, the code selects the matching word, finds the byte position, adjusts the cursor back from post-incremented loads, and subtracts the original pointer to produce length.

Dependencies: Includes `<sys/asm.h>`; selected by ARC64 ABI and M128 macros.

Integration points: Its scan logic is reused conceptually in `strcat.S`.

Risks: Pointer adjustment after post-increment loads is the main source of off-by-one or off-by-word errors.

Test/build signals: Test lengths 0 through chunk size plus one, long strings, and all byte positions of the terminator in both ABI modes.
