# Research: sources/valgrind/memcheck/tests/ppc64/power_ISA2_07.c

## Purpose

`ppc64/power_ISA2_07.c` checks 64-bit PowerPC support for ISA 2.07 byte and halfword reservation load instructions when enabled by the build system.

## Important APIs and Data Structures

The conditional `test_reservation` uses `unsigned long` base/offset/result variables, `arrB` for byte data, aligned `arrH` for halfword data, and inline assembly for `lbarx` and `lharx`.

## Control Flow

When `HAS_ISA_2_07` is defined, `main` calls `test_reservation`. The helper computes 64-bit base and offset values, loads them into registers 20 and 21, runs the two reservation loads, and prints `unsigned long` results.

## Dependencies

It depends on `stdio.h`, `config.h`, PowerPC 64-bit inline assembly, and the makefile's conditional ISA 2.07 flags.

## Integration Points

The source integrates with ppc64 `.vgtest` and stdout expectations, including little-endian variants, to validate Valgrind's instruction emulation for Power8-style reservation loads.

## Risks

The test becomes a no-op if `HAS_ISA_2_07` is not defined. Output width and endian handling differ from ppc32, so changing integer types can break expected results.

## Test and Build Signals

Signals are successful build under `@FLAG_M64@` and expected `lbarx`/`lharx` output on ISA 2.07-capable ppc64 configurations.
