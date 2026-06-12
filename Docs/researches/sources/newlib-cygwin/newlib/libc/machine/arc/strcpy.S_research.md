# Research: sources/newlib-cygwin/newlib/libc/machine/arc/strcpy.S

Purpose: Implements a baseline optimized ARC `strcpy` for ARC601 or targets without barrel-shifter support.

Important APIs/data structures: Exports `strcpy`; uses destination and source cursors plus word and byte masks to detect NUL in copied data.

Control flow: It performs bytewise copying until alignment or small cases are resolved, then word-copies in a loop. When a zero byte is found in a word, the code switches to bytewise completion so the destination ends at the copied terminator.

Dependencies: Uses `asm.h`; selected for non-size/non-RF16 builds when `__ARC601__` or no `__ARC_BARREL_SHIFTER__` applies.

Integration points: Part of the mutually exclusive ARC `strcpy` implementation set with barrel-shifter variants and generic stub.

Risks: Lower-feature target support means instruction selection is important; final-byte handling must not omit or over-copy the terminator.

Test/build signals: ARC601/no-barrel builds and `strcpy` tests around alignment and small string lengths.
