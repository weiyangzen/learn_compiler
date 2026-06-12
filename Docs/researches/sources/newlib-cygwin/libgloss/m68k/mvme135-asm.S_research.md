# Research: sources/newlib-cygwin/libgloss/m68k/mvme135-asm.S

## Purpose

Provides assembly exception-vector and context-save/restore routines used by the MVME GDB remote stub.

## Important APIs and Data Structures

Exports `setup_vectors`, `exceptionHandler`, `return_to_super`, `return_to_user`, `_debug_level7`, `_catchException`, and `remcomHandler`. Uses globals from `mvme-stub.c` such as `registers`, `lastFrame`, `superStack`, `exceptionHook`, `stackPtr`, `handle_exception`, and `exceptionSize`.

## Control Flow

`setup_vectors` builds a VBR table, preserving monitor vectors where needed and installing `_catchException` for debugger-handled exceptions. `_catchException` saves CPU/FPU state and exception frames for either 68020-style or 68000-style frames, records vector numbers, and calls the exception hook/remcom handler. Return helpers rebuild frames and execute `rte`.

## Dependencies

Depends on `asm.h`, m68k/68020 exception formats, optional 68881 support, and the C data structures in `mvme-stub.c`.

## Integration Points

This is the assembly half of the MVME remote debugger. It connects CPU exceptions to the C packet protocol and restores execution after GDB continue/step.

## Risks

Exception-frame offsets are architecture-specific and fragile. Incorrect VBR setup can break monitor I/O or abort handling. The `exceptionHandler` visible body is effectively inert before unreachable legacy code.

## Test and Build Signals

Signals include vectors installed by `setup_vectors`, breakpoints entering `handle_exception`, registers saved into the shared array, and `return_to_user`/`return_to_super` resuming with `rte`.
