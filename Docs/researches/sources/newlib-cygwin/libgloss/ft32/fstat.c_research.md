# Research: sources/newlib-cygwin/libgloss/ft32/fstat.c

## Purpose
Provides ft32 libgloss runtime support for fills a stat structure for an open descriptor. The file is 29 lines and belongs to the `ft32` libgloss area.

## Important APIs/data structures
- Exported or file-local C entry points: `_fstat`.
- Included interfaces: `<sys/stat.h>`, `"glue.h"`.

## Control flow
- Control flow is intentionally shallow: this component defines constants, declarations, or one-step wrappers consumed by adjacent startup/syscall objects.

## Dependencies
- Direct includes are `<sys/stat.h>`, `"glue.h"`.

## Integration points
- Integrated through newlib's low-level syscall hooks; higher-level libc routines such as stdio, malloc, time, and process APIs resolve to these symbols when this BSP is linked.

## Risks
- `struct stat` layout conversion is target-sensitive; missing fields or mode bits can affect stdio and filesystem probing.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.
