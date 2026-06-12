# Research: sources/valgrind/VEX/useful/show_fp_state.c

## Purpose

`show_fp_state.c` captures and prints the raw x87 FPU save image and decoded environment fields. It is a diagnostic aid for understanding x87 register tags, top-of-stack state, control/status words, and saved 80-bit register bytes.

## Important APIs and Data Structures

- `Fpu_State` contains `env[14]` 16-bit environment words and `reg[80]` bytes for eight 10-byte FP registers.
- Macros define environment offsets, register byte layout, exception/status flag bits, and tag values.
- `fp_get_tos()`, `fp_get_tag()`, `fp_get_statusword_flag()`, and `fp_get_controlword_flag()` decode fields from global `m_fpu_state`.
- `printFpuState()` prints registers, tags, control/status words, condition codes, instruction pointer, code selector, operand offset, and operand selector.
- `show()` prints the raw 108-byte save image as hex.

## Control Flow

`main()` first initializes the FPU and saves it with `fnsave`, then prints the decoded state. It then executes inline x87 instructions to load two integers onto the FP stack, saves state again, prints the decoded state, and dumps raw bytes.

## Dependencies

The program depends on x86 32-bit-style inline assembly (`finit`, `fnsave`, `fildl`, stack manipulation with `esp`), `<stdio.h>`, and `<assert.h>`. It assumes the legacy 108-byte x87 save format.

## Integration Points

This utility informs VEX x87 state conversion and validation work, especially files that need to map real x87 save images onto VEX guest FP state.

## Risks

The inline assembly is architecture- and ABI-specific and may not compile or run correctly on x86-64 without adjustment. `fnsave` also resets the FPU as a side effect. The code assumes a fixed save-image size and layout.

## Test and Build Signals

Signals include successful x86 build, `assert(sizeof(Fpu_State)==108)`, readable decoded output after `finit`, and expected tag/top changes after loading two integer values.
