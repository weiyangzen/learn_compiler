# Research: sources/newlib-cygwin/libgloss/xtensa/clibrary_init.c

## Purpose

`clibrary_init.c` performs minimal Xtensa C library process initialization before `main`.

## Important APIs/Data Structures

- Global `const char *__progname`.
- Entry point `__clibrary_init(int argc, char **argv, char **envp, void (*init)(void), void (*fini)(void))`.
- Sets `environ`, calls `init`, and registers `fini` with `atexit`.

## Control Flow

Startup code passes argc/argv/envp and optional init/fini hooks. The function records the program name from `argv[0]`, installs the environment pointer, invokes constructors through `init`, and schedules destructors through `atexit(fini)`.

## Dependencies

It depends on `<stdlib.h>` for `atexit` and `<unistd.h>` for `environ`.

## Integration Points

`crt1-boards.S` and `crt1-sim.S` call this function before invoking user `main`.

## Risks

`argc` is unused directly, and `__progname` remains null if `argv` is null. Destructors depend on `exit` later running atexit handlers.

## Test/Build Signals

C/C++ startup tests should verify `environ`, `__progname`, constructors, and destructors.
