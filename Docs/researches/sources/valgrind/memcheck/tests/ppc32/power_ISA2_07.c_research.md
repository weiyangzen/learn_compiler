# Research: sources/valgrind/memcheck/tests/ppc32/power_ISA2_07.c

## Purpose

`ppc32/power_ISA2_07.c` checks 32-bit PowerPC support for ISA 2.07-era byte and halfword reservation load instructions when the build host/toolchain advertises that ISA level.

## Important APIs and Data Structures

The file conditionally defines `test_reservation` under `HAS_ISA_2_07`. It uses `arrB` for byte-oriented reservation loading, aligned `arrH` for halfword loading, and inline assembly for `lbarx` and `lharx`.

## Control Flow

`main` calls `test_reservation` only when `HAS_ISA_2_07` is defined. The helper computes base/offset pairs, places them in registers 20 and 21, executes `lbarx` and `lharx`, and prints the loaded values.

## Dependencies

It depends on `stdio.h`, `config.h`, PowerPC inline assembly, and build-system flags such as `-mhtm -mcpu=power8` plus `-DHAS_ISA_2_07`.

## Integration Points

This source is built by the ppc32 automake fragment and is matched against ppc32 ISA 2.07 expected output. It exercises Valgrind instruction decoding/emulation for reservation-form loads.

## Risks

Without correct ISA flags, assemblers may reject `lbarx` or `lharx`; with the macro absent, the test compiles but performs no instruction checks. Pointer casts to `unsigned` are specific to 32-bit mode.

## Test and Build Signals

The expected signal on ISA 2.07-capable ppc32 builds is stdout for `lbarx` and `lharx`. On non-capable builds, successful compilation with no test body is the intended fallback.
