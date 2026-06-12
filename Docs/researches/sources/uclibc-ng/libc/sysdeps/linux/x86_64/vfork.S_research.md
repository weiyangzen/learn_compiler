# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/vfork.S

## Purpose

Implements the x86_64 `__vfork` entry point for uClibc-ng, using the Linux `vfork` syscall when available and falling back to `fork` at assembly-time when `__NR_vfork` is missing.

## Important APIs/Data Structures

Exports hidden `__vfork`, weak-aliases it to public `vfork`, and marks `vfork` hidden for libc internal calls. The only data movement of note is saving the caller return address in `%rdi` across `syscall` so the stack frame is restored before returning.

## Control Flow

`__vfork` pops the return PC, loads `__NR_vfork` into `%eax`, enters the kernel with `syscall`, pushes the return PC back, branches to `__syscall_error` for Linux negative errno range values, and otherwise returns to the caller.

## Dependencies

Depends on `<sys/syscall.h>`, the x86_64 syscall ABI, and the common uClibc syscall error symbol. It relies on Linux preserving `%rdi` across the syscall path used here.

## Integration Points

Integrated as the x86_64 implementation of POSIX `vfork`; callers see the libc symbol while internal code can call the hidden implementation. It shares semantics with process creation and exec paths.

## Risks

The routine is stack-sensitive because `vfork` must not create an ordinary caller frame. Any register-save or prologue change could corrupt the return path or violate `vfork` constraints. Error detection must stay aligned with Linux `-4095..-1` errno convention.

## Test/Build Signals

Build signals are successful x86_64 assembly and linking of `vfork`/`__vfork`. Runtime smoke signals include parent receives child pid, child receives zero, and syscall errors set `errno` through `__syscall_error`.
