# Research: sources/newlib-cygwin/libgloss/nds32/_chmod.S

## Purpose
This NDS32 wrapper exposes `_chmod` through the normal simulator syscall ABI.

## Important APIs/Data Structures
Important symbols: `_chmod`. Generated wrapper forms: `_chmod via SYS_WRAPPER(SYS_chmod)`.

## Control Flow
The `SYS_WRAPPER` macro emits `_chmod`, executes `syscall SYS_chmod`, and jumps to `__syscall_error_handler` to normalize `-1` returns into `errno`.

## Dependencies
It depends on `../syscall.h`, `syscall_extra.h`, and the shared `__syscall_error_handler` object.

## Integration Points
It is one of the syscall objects collected into NDS32 `libgloss.a`.

## Risks
The wrapper is omitted in virtual-hosting mode, so build flags directly change symbol availability and syscall mechanism.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that NDS32 `Makefile.inc` includes this in `libgloss.a` or installs it as CRT support, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
