# Research: sources/newlib-cygwin/libgloss/epiphany/access.c

## Purpose
Provides epiphany libgloss runtime support for checks pathname accessibility using stat data. The file is 32 lines and belongs to the `epiphany` libgloss area.

## Important APIs/data structures
- Exported or file-local C entry points: `access`.
- Included interfaces: `<fcntl.h>`, `<sys/stat.h>`, `<unistd.h>`.

## Control flow
- `access` calls `stat`, accepts directories, checks write permission when `W_OK` is requested, and otherwise treats existing files as accessible.

## Dependencies
- Direct includes are `<fcntl.h>`, `<sys/stat.h>`, `<unistd.h>`.

## Integration points
- Integrated as a epiphany support object alongside startup and syscall objects in the libgloss BSP library.

## Risks
- The main risk is accidental drift from the architecture ABI or from the sibling build objects that expect these names and sections.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.
