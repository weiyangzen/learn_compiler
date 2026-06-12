# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_excpt_timer.S

## Purpose
Minimal CP0 Count/Compare timer helper and interrupt handler for timing or profiling basic interrupt operation.

## Important APIs/data structures
Exports `_count_wrap`, `mips_start_minimal_counter`, `_mips_isr_sw0`, `_mips_interrupt`, and `mips_stop_minimal_counter`.

## Control flow
Start disables interrupts, enables timer interrupt mask and global IE, clears wrap count, initializes Count/Compare, and restores Status. ISR variants increment `_count_wrap`, clear Compare, and `eret`. Stop reads Count before and after disabling, accounts for wrap, stores wrap and current count through caller pointers, clears timer mask, and restores interrupts.

## Dependencies
Depends on CP0 Count/Compare/Status behavior and MIPS exception return.

## Integration points
Provides a simple interrupt target for HAL vectored or fallback interrupt paths.

## Risks
The symbol names overlap common interrupt handlers, so linking it can override default weak paths. Counter wrap accounting is minimal and interrupt-source specific.

## Test/build signals
Runtime validation should start/stop the counter around known delays and confirm interrupt counts increment under both specific SW0 and fallback interrupt handlers.
