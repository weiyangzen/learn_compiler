# Research: sources/newlib-cygwin/newlib/libc/machine/arm/strcmp-arm-tiny.S

Purpose: Provides a compact ARM `strcmp` implementation.

Important APIs/data structures: Uses standard `strcmp` ABI with `r0` and `r1` string pointers and result in `r0`. Includes `arm_asm.h` for assembler conventions.

Control flow: A byte loop loads one byte from each string, compares them, continues while equal and nonzero, and returns the byte subtraction at the first difference or terminator.

Dependencies: Includes `arm_asm.h`; intended for configurations where code size is more important than word/vector scanning.

Integration points: Listed ARM machine sources include `strcmp.S`, while this tiny file is a selectable implementation companion for ARM strcmp logic in the machine directory.

Risks: Simple bytewise behavior is low risk, but signedness must remain unsigned-byte subtraction to match C `strcmp` expectations.

Test/build signals: `strcmp` tests for equal strings, prefixes, high-bit bytes, and first-character differences validate this implementation.
