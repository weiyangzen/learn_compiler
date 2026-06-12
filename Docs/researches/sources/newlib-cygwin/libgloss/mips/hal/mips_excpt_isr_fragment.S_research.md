# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_excpt_isr_fragment.S

## Purpose
Template assembly fragment for a single vectored interrupt entry, parameterized by preprocessor symbols such as `DEF`, `ISR`, and `REF`.

## Important APIs/data structures
Defines aliases from numeric vector names to semantic software/hardware interrupt names and emits one global vector symbol `DEF`. It references weak handler `ISR` and fallback `__isr_vec_fallback`.

## Control flow
The emitted vector contains a patchable first instruction, loads the handler address, branches to fallback if absent, and jumps to the specific ISR if present.

## Dependencies
Depends on MIPS/microMIPS encoding differences, `<mips/cpu.h>`, `<mips/asm.h>`, and external preprocessor definitions supplied by the build.

## Integration points
Used repeatedly by the build system to generate ISR vector slots. `_mips_intpatch` later patches handler addresses or the first instruction in these fragments.

## Risks
Instruction offsets are byte-order and microMIPS sensitive; they must stay synchronized with `_mips_intpatch`. Missing build definitions would generate invalid symbols.

## Test/build signals
Validate generated object disassembly for normal MIPS and microMIPS, and run interrupt dispatch tests for specific and fallback handlers.
