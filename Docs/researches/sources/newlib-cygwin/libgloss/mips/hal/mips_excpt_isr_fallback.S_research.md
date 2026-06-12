# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_excpt_isr_fallback.S

## Purpose
Fallback interrupt vector fragment used when a specific vectored interrupt handler is missing.

## Important APIs/data structures
Exports `__isr_vec_fallback`. Uses weak `_mips_interrupt` as the common interrupt handler.

## Control flow
The vector repeatedly loads `_mips_interrupt`; if no handler is linked it loops, otherwise it jumps to that handler.

## Dependencies
Depends on MIPS assembly headers and alignment matching `__isr_vec_space`.

## Integration points
Target of generated ISR fragments from `mips_excpt_isr_fragment.S` when their specific weak ISR symbol is absent.

## Risks
If no common interrupt handler exists, the CPU spins in exception context. The vector size and alignment must match the patching/registering code.

## Test/build signals
Validate assembled section alignment and trigger an interrupt with only `_mips_interrupt` linked, then with no handler to confirm fail-stop behavior.
