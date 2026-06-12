# Research: sources/newlib-cygwin/libgloss/epiphany/epiphany-ivthandlers.S

## Purpose
Defines default interrupt, trap, or exception vector wiring for epiphany startup code, giving unhandled events a predictable dispatch path. The file is 192 lines and belongs to the `epiphany` libgloss area.

## Important APIs/data structures
- Assembly/linker-visible labels: `_DEFAULT_ISR_CALLBACK`, `_DEFAULT_ISR_CALLBACK_FOR_sw_exception_v`, `_ISR_VECTOR`, `__dispatcher`, `.sw_exception_v`, `.page_miss_v`, `.timer0_expired_v`, `.timer1_expired_v`, `.message_v`, `.dma0_v`, `.dma1_v`, `.wand_v`, `.soft_v`.

## Control flow
- Control flow is intentionally shallow: this component defines constants, declarations, or one-step wrappers consumed by adjacent startup/syscall objects.

## Dependencies
- No external source was inspected; dependencies are limited to the object/linker contract implied by this file and the architecture BSP build.

## Integration points
- Integrated as a epiphany support object alongside startup and syscall objects in the libgloss BSP library.

## Risks
- Simulator trap numbers and argument registers are external ABI contracts; mismatches show up only under the matching simulator/debugger.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.

## File-Specific Notes
- Notable implementation tokens are `trap`.
- Source comments identify the component as: # EPIPHANY implementation of wrappers over user C ISR () .section RESERVED_CRT0,"a",@progbits     ;
