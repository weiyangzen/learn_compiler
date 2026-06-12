# Research: sources/newlib-cygwin/libgloss/ft32/kill.c

## Purpose
Provides ft32 libgloss runtime support for handles signal delivery requests, usually by validating the current pid. The file is 29 lines and belongs to the `ft32` libgloss area.

## Important APIs/data structures
- Exported or file-local C entry points: `_kill`.
- Included interfaces: `"glue.h"`.

## Control flow
- Control flow is intentionally shallow: this component defines constants, declarations, or one-step wrappers consumed by adjacent startup/syscall objects.

## Dependencies
- Direct includes are `"glue.h"`.

## Integration points
- Integrated through newlib's low-level syscall hooks; higher-level libc routines such as stdio, malloc, time, and process APIs resolve to these symbols when this BSP is linked.

## Risks
- The main risk is accidental drift from the architecture ABI or from the sibling build objects that expect these names and sections.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.
