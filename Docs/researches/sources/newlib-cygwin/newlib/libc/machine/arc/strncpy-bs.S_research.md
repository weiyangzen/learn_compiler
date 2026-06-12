# Research: sources/newlib-cygwin/newlib/libc/machine/arc/strncpy-bs.S

Purpose: Provides a barrel-shifter ARC `strncpy` implementation for non-ARC601 performance builds.

Important APIs/data structures: Exports `strncpy`; `r0` is destination return, `r1` source, `r2` length, with destination/source cursors and zero-byte masks in working registers. It calls or branches to `__strncpy_bzero` for padding.

Control flow: If count is zero it returns. It copies bytes until useful alignment, then word-copies while tracking NUL bytes. When source terminates before count, it writes the NUL and pads the remaining destination range with zeros through the bzero helper; otherwise it stops after exactly `n` bytes.

Dependencies: Includes `asm.h`; requires `__ARC_BARREL_SHIFTER__` and not `__ARC601__`, excluding size/RF16 builds.

Integration points: Depends on `__strncpy_bzero` from the selected `memset` assembly file.

Risks: Correct `strncpy` padding is easy to regress, especially across word-tail and endian-specific paths.

Test/build signals: Test zero count, source shorter/equal/longer than count, unaligned buffers, and padding bytes.
