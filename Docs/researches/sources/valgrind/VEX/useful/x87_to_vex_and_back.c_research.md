# Research: sources/valgrind/VEX/useful/x87_to_vex_and_back.c

## Purpose

`x87_to_vex_and_back.c` is a test framework for converting between a real x87 108-byte save image and VEX's x86 floating-point guest-state representation. It captures real x87 state, converts it to VEX state, converts back to x87 format, and prints all stages.

## Important APIs and Data Structures

- Includes VEX base types, `libvex_ir.h`, and x86 guest-state offsets from `../priv/guest-x86/gdefs.h`.
- Includes `fp_80_64.c` with `USED_AS_INCLUDE` to reuse `convert_f64le_to_f80le()` and `convert_f80le_to_f64le()`.
- `Fpu_State` mirrors the x87 environment/register save layout.
- `x87_to_vex()` reads x87 tags/top and 80-bit register images into VEX `Double` registers, `FTAG` bytes, and `FTOP`.
- `vex_to_x87()` initializes x87 environment defaults, converts VEX doubles to 80-bit register images, rebuilds tag word, and writes top-of-stack.
- `capture_convert_show()` captures, converts, prints, reconverts, and prints again.

## Control Flow

`main()` allocates x87 and VEX buffers, initializes the FPU, and captures/prints three states: empty initialized FPU, after `fldpi`, and after several stack/math operations. Each capture uses `fsave`, converts to VEX, converts back to x87, prints both representations, then reconverts the reconstructed x87 state to VEX for comparison.

## Dependencies

The program depends on x86 x87 inline assembly, VEX x86 guest-state offset macros (`OFFB_F0`, `OFFB_FTAG0`, `OFFB_FTOP`), the conversion routines from `fp_80_64.c`, standard C allocation/printing/assertion headers, and assumptions about the 108-byte save format.

## Integration Points

This file directly exercises the boundary between real x87 state and VEX x86 guest state. It is useful for validating VEX's representation of `F0`..`F7`, `FTAG0`.., and `FTOP` against native saved state.

## Risks

The converter collapses all non-empty x87 tags to full VEX tags and reconstructs non-empty tags as valid, losing zero/special tag detail. The underlying 80/64 conversion does not preserve NaN identity and has limited rounding. The harness is x86-specific, uses `fsave` side effects, and returns `1` even on normal completion.

## Test and Build Signals

Signals include successful x86 build with access to VEX private x86 guest offsets, successful captures without assertions, readable before/after state dumps, and consistent VEX state after x87-to-VEX-to-x87-to-VEX round trips for supported finite values.
