# Research: sources/newlib-cygwin/libgloss/cris/irqtable.S

## Purpose
Defines default interrupt, trap, or exception vector wiring for cris startup code, giving unhandled events a predictable dispatch path. The file is 82 lines and belongs to the `cris` libgloss area.

## Important APIs/data structures
- Assembly/linker-visible labels: `__irqtable_at_irq3`, `_.irq`.

## Control flow
- Control flow is intentionally shallow: this component defines constants, declarations, or one-step wrappers consumed by adjacent startup/syscall objects.

## Dependencies
- No external source was inspected; dependencies are limited to the object/linker contract implied by this file and the architecture BSP build.

## Integration points
- Integrated as a cris support object alongside startup and syscall objects in the libgloss BSP library.

## Risks
- The main risk is accidental drift from the architecture ABI or from the sibling build objects that expect these names and sections.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.

## File-Specific Notes
- Source comments identify the component as: .section .startup,"ax" #if defined (__ELF__) || defined (IN_CRT0)
