# Research: sources/newlib-cygwin/newlib/libc/machine/arc/strcpy-bs-arc600.S

Purpose: Implements `strcpy` optimized for ARC600 targets with barrel-shifter support.

Important APIs/data structures: Exports `strcpy`; `r0` is destination/return, `r1` source, and working registers hold loaded words and byte masks.

Control flow: It aligns and copies bytes until suitable for word transfers, then loops loading/storing words while checking for a zero byte. When a NUL byte appears in a word, endian-specific code writes only through the terminator, then returns the original destination.

Dependencies: Requires `asm.h`, non-size/non-RF16 build, `__ARC600__`, and `__ARC_BARREL_SHIFTER__`.

Integration points: ARC600-specific counterpart to `strcpy-bs.S`, `strcpy.S`, and `strcpy-stub.c`.

Risks: The routine must avoid writing bytes beyond the NUL terminator in the final word; ARC600 pipeline/alignment assumptions may not hold on other cores.

Test/build signals: ARC600 barrel-shifter build and `strcpy` tests for unaligned source/destination, short strings, and terminators in each byte lane.
