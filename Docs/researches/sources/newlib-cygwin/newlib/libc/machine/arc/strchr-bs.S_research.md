# Research: sources/newlib-cygwin/newlib/libc/machine/arc/strchr-bs.S

Purpose: Implements `strchr` for ARC barrel-shifter targets that do not use the `norm`-specialized file.

Important APIs/data structures: Exports `strchr`; uses `r0` for input pointer/return, `r1` for target byte, and working registers for replicated-byte masks and zero-byte detection.

Control flow: The function handles initial misalignment, loads aligned words, computes zero-byte and target-byte masks, and loops until either target or terminator appears. Little- and big-endian sections differ in how they isolate the first matching byte and return null when the terminator precedes the target.

Dependencies: Includes `asm.h`; gated for non-size, non-RF16 builds with `__ARC_BARREL_SHIFTER__` and either ARC600 or no `__ARC_NORM__` on non-ARC601 targets.

Integration points: Chosen beside `strchr-bs-norm.S`, `strchr.S`, and `strchr-stub.c` according to ISA feature macros.

Risks: Similar symbols across multiple files require mutually exclusive build guards. Unaligned first-word handling is subtle.

Test/build signals: Barrel-shifter configurations should compile one `strchr` and pass byte-search tests around alignment and terminator ordering.
