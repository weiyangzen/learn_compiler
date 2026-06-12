# Research: sources/newlib-cygwin/libgloss/m68k/atari/atari-execve.c

## Purpose

`execve` is an unsupported process replacement stub.

## Important APIs and Data Structures

`execve(char *, char **, char **)` sets `errno = ENOSYS`, returns -1, and emits `stub_warning(execve)`. Although GEMDOS has Pexec wrappers elsewhere, this file does not implement POSIX exec semantics.

## Control Flow

Control flow is intentionally minimal: the function ignores its semantic arguments, stores `ENOSYS` in `errno`, returns -1, and relies on the linker warning section from `libnosys/warning.h` to alert users.

## Dependencies

Depends on newlib headers for the POSIX prototype and `libnosys/warning.h` for the `stub_warning` symbol. It includes Atari errno headers only for consistency with neighboring syscall files.

## Integration Points

Built into `libatari-tos.a` so applications link successfully even when they reference unsupported POSIX calls. The behavior advertises lack of support at link time and runtime.

## Risks

Programs that assume full POSIX process, ownership, or link semantics will fail at runtime. The stubs are useful for link completeness but can hide missing platform functionality until exercised.

## Test and Build Signals

Build signals are a compiled object plus a GNU linker warning when referenced. Runtime signals are deterministic `-1` returns and `errno == ENOSYS`.
