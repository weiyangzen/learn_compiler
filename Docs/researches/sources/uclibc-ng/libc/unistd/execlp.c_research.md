# Research: sources/uclibc-ng/libc/unistd/execlp.c

## Purpose

Thin selector translation unit that builds the `execlp` implementation from shared `exec.c`.

## Important APIs/Data Structures

Defines `L_execlp` and includes `exec.c`; the public API emitted is `execlp` plus any hidden libc alias defined in the shared body.

## Control Flow

The compiler preprocesses `exec.c` with `L_execlp` set, so only the guarded `execlp` branch is compiled in this object.

## Dependencies

Depends on `exec.c` and the build-system omission rules that prevent compiling the multi-source body directly.

## Integration Points

Integrated with the exec-family object split so each public wrapper has its own object while sharing one source body.

## Risks

The selector macro must match the guard in `exec.c`; a typo produces an empty or wrong object and link failures.

## Test/Build Signals

Build signal is an object exporting `execlp` and exec-family runtime tests covering that wrapper.
