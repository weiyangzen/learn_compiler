# Research: sources/nasm/test/a32offs.asm

## Purpose
`a32offs.asm` verifies address-size override behavior for `loop` instructions across 16-bit and 32-bit modes.

## Important APIs/Data Structures
The fixture uses `bits 16`, labels `foo` and `bar`, explicit `a32 loop`, `loop ..., ecx`, then `bits 32`, labels `baz` and `qux`, explicit `a16 loop`, and `loop ..., cx`. It defines unoptimized and optimized test variants.

## Control Flow
The assembled code is a sequence of self-referential or nearby loop instructions. The control-flow intent is to force NASM to encode loop address-size choices under both optimization modes.

## Dependencies
It depends on NASM instruction encoding, address-size prefix selection, `loop` register selection rules, and optimizer behavior under `-O0` and `-Ox`.

## Integration Points
The test harness assembles to flat binary and compares `a32offs.bin`, stdout, and stderr for both optimization levels.

## Risks
Small label-distance or optimizer changes can alter encoded offsets or prefixes. The test is intentionally low-level and sensitive to instruction-length decisions.

## Test/Build Signals
Passing signals are identical expected binaries under the named test modes and no unexpected diagnostics.
