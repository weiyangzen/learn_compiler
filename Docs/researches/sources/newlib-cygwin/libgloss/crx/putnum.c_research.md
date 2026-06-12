# Research: sources/newlib-cygwin/libgloss/crx/putnum.c

## Purpose
Provides crx libgloss runtime support for implements `putnum`. The file is 40 lines and belongs to the `crx` libgloss area.

## Important APIs/data structures
- Exported or file-local C entry points: `putnum`.
- Included interfaces: `<_ansi.h>`.

## Control flow
- Control flow is intentionally shallow: this component defines constants, declarations, or one-step wrappers consumed by adjacent startup/syscall objects.

## Dependencies
- Direct includes are `<_ansi.h>`.

## Integration points
- Integrated as a crx support object alongside startup and syscall objects in the libgloss BSP library.

## Risks
- The main risk is accidental drift from the architecture ABI or from the sibling build objects that expect these names and sections.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.
