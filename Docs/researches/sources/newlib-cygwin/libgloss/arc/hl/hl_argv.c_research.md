# Research: sources/newlib-cygwin/libgloss/arc/hl/hl_argv.c

## Purpose

`hl_argv.c` implements hostlink-backed argument length and argument string retrieval.

## Important APIs and Data Structures

Important APIs are `_hl_argvlen(int)`, `_hl_argv(int,char *)`, and public wrappers `_argvlen` and `_argv`. They use `HL_SYSCALL_ARGV` with message formats `i:i` and `ip:`.

## Control Flow

`_hl_argvlen` asks the host for the buffer length for one argument. `_hl_argv` first asks for the length, then sends the destination pointer and length so the host can return the argument data. Public functions delegate directly.

## Dependencies

It depends on `hl_api.h` for message calls and `hl_toolchain.h` for toolchain attributes.

## Integration Points

The APIs are consumed by `arc-main-helper.c` during startup argument construction.

## Risks

The caller must provide a buffer at least `_argvlen` bytes long. Host-provided lengths control stack allocation and must be trusted carefully.

## Test and Build Signals

Build signals are compiled hostlink argument functions. Runtime signals include copied argv strings matching host invocation and proper NULL termination by the startup helper.
