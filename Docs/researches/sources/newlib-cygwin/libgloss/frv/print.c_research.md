# Research: sources/newlib-cygwin/libgloss/frv/print.c

## Purpose
Provides frv libgloss runtime support for implements `_print`. The file is 26 lines and belongs to the `frv` libgloss area.

## Important APIs/data structures
- Exported or file-local C entry points: `_print`.
- Included interfaces: `"glue.h"`.

## Control flow
- Control flow is intentionally shallow: this component defines constants, declarations, or one-step wrappers consumed by adjacent startup/syscall objects.

## Dependencies
- Direct includes are `"glue.h"`.

## Integration points
- Integrated as a frv support object alongside startup and syscall objects in the libgloss BSP library.

## Risks
- The main risk is accidental drift from the architecture ABI or from the sibling build objects that expect these names and sections.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.
