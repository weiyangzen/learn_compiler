# Research: sources/newlib-cygwin/libgloss/nds32/_close.S

## Purpose
This NDS32 wrapper exposes `_close` through the virtual-hosting `BREAK` ABI when `__NDS32_VH__` is enabled, and otherwise falls back to the normal syscall wrapper where present.

## Important APIs/Data Structures
Important symbols: `_close`, `_close`. Generated wrapper forms: `_close via SYS_WRAPPER(SYS_close)`, `_close via TYPE1(VH_CLOSE)`.

## Control Flow
In virtual-hosting mode the `TYPE1` macro from `vh.h` emits a function that executes `BREAK VH_CLOSE` and applies that macro family's errno rule; non-VH sections use `SYS_WRAPPER` when present.

## Dependencies
It depends on `vh.h` for virtual-hosting macros, `_impure_ptr` for errno storage, and/or `syscall_extra.h` for normal syscall wrappers.

## Integration Points
It satisfies a Newlib underscored syscall hook in `libgloss.a` for both virtual-hosted and normal NDS32 environments.

## Risks
The selected preprocessor mode must match the execution environment; VH wrappers require a monitor that handles the reserved `BREAK` numbers.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that NDS32 `Makefile.inc` includes this in `libgloss.a` or installs it as CRT support, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
