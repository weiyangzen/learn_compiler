# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/microblaze/Makefile.arch

## Purpose
- Architecture source-list fragment for microblaze; it tells the NPTL Linux build which C or assembly overrides to compile for libpthread and libc.

## Important APIs/Data Structures
- Make variables: `libpthread_linux_arch_SSRC`, `libpthread_linux_arch_CSRC`, `libc_linux_arch_CSRC`, and architecture-specific `CFLAGS`/`ASFLAGS` additions where present.

## Control Flow
- No runtime control flow; the global make rules read these variables after the architecture `Makefile` includes this fragment.

## Dependencies
- Depends on matching files named in the variables, commonly `pthread_once.c`, `pthread_once.S`, and `fork.c`; some architectures add stack-protector or `USE___THREAD` flags.

## Integration Points
- This is the integration point between per-architecture syscall/TLS code and the shared libpthread build recipes.

## Risks
- Wrong source-list classification can build the generic implementation instead of the arch-tuned one; flag changes affect ABI-sensitive TLS and assembler code.

## Test/Build Signals
- Build signal is that the target architecture links libpthread/libc with the listed override objects and no unresolved `ARCH_FORK`, TLS, or pthread-once symbols.
