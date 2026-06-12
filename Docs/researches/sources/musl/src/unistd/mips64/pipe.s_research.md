# Research: sources/musl/src/unistd/mips64/pipe.s

## Purpose
This assembly source implements POSIX unistd API behavior as thin syscall wrappers or small libc helpers.

## Important APIs/data structures
exported/global labels: `pipe`; important registers mentioned: `ra`; notable instructions/directives include `pipe`, `lui`, `daddiu`, `daddu`, `li`, `syscall`, `beq`, `nop`, `ld`, `jr`, `dsubu`, `sw`, `move`.

## Control flow
the wrapper invokes the pipe syscall and stores the two returned descriptors according to that architecture’s multi-register return convention.

## Dependencies
target architecture assembler, calling convention, and musl symbol visibility macros.

## Integration points
linked only for the matching musl architecture subdirectory.

## Risks
register assignment, stack alignment, and callee-saved preservation must exactly match the architecture ABI.

## Test/build signals
build signal: assembled only by the matching musl architecture build; runtime signal: thread creation, cancellation, TLS, atomic, or pipe tests on that architecture should exercise this wrapper.
