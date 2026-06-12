# Research: sources/uclibc-ng/libc/unistd/execl.c

## Purpose

Thin selector translation unit that builds the `execl` implementation from shared `exec.c`.

## Important APIs/Data Structures

Defines `L_execl` and includes `exec.c`; the public API emitted is `execl` plus any hidden libc alias defined in the shared body.

## Control Flow

The compiler preprocesses `exec.c` with `L_execl` set, so only the guarded `execl` branch is compiled in this object.

## Dependencies

Depends on `exec.c` and the build-system omission rules that prevent compiling the multi-source body directly.

## Integration Points

Integrated with the exec-family object split so each public wrapper has its own object while sharing one source body.

## Risks

The selector macro must match the guard in `exec.c`; a typo produces an empty or wrong object and link failures.

## Test/Build Signals

Build signal is an object exporting `execl` and exec-family runtime tests covering that wrapper.
