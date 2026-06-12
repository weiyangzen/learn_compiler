# Research: sources/newlib-cygwin/libgloss/ft32/sim-open.S

## Purpose
sim-open.S -- open interface for FT32 simulator The file is 39 lines and belongs to the `ft32` libgloss area.

## Important APIs/data structures
- Assembly/linker-visible labels: `_open`, `open`.
- Included interfaces: `"syscall.h"`.

## Control flow
- Control flow is intentionally shallow: this component defines constants, declarations, or one-step wrappers consumed by adjacent startup/syscall objects.

## Dependencies
- Direct includes are `"syscall.h"`.
- Referenced syscall/host operation constants include `SYS_open`.
- Runtime/link dependencies: global `errno` and newlib error reporting.

## Integration points
- Integrated as a ft32 support object alongside startup and syscall objects in the libgloss BSP library.

## Risks
- Error reporting must preserve newlib expectations for `errno`; returning host error codes directly would break callers.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.

## File-Specific Notes
- The file mentions operation constants `SYS_open`.
- Notable implementation tokens are `errno`, `SYS_`.
- Source comments identify the component as: sim-open.S -- open interface for FT32 simulator
