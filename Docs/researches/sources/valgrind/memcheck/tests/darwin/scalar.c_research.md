# Research: sources/valgrind/memcheck/tests/darwin/scalar.c

## Purpose

`sources/valgrind/memcheck/tests/darwin/scalar.c` is the broad Darwin scalar syscall-parameter test driver. The source is 1874 lines and is intentionally small or targeted so the expected Memcheck behavior is easy to isolate.

## Important APIs and Data Structures

includes #include "../../memcheck.h", #include "scalar.h", #include <unistd.h>, #include <sched.h>, #include <signal.h>, #include <sys/shm.h>; macros CLONE_PARENT_SETTID, FUTEX_WAIT; data types our_sigaltstack, fake_aio_ring; functions main; notable calls/client APIs malloc, free, new, delete, VALGRIND_, poll, execve, sbrk, mmap, munmap, mprotect, fork, vfork, wait. Source comments identify the intent as: See memcheck/tests/x86-linux/scalar.c for an explanation of what this test / uninitialised, but we know px[0] is 0x0.

## Control Flow

Control flow starts at `main`, creates parent/child process paths and checks behavior across process boundaries, then uses thread or semaphore coordination before triggering the diagnostic, then allocates memory and then inspects, frees, corrupts, or intentionally misuses it, then uses Valgrind/Memcheck client requests to manipulate shadow state or query diagnostics, then invokes OS or libc syscalls whose parameters Memcheck should validate, and exits after the expected diagnostic or platform behavior has been produced.

## Dependencies

It depends on headers: #include "../../memcheck.h", #include "scalar.h", #include <unistd.h>, #include <sched.h>, #include <signal.h>, #include <sys/shm.h>, #include <sys/socket.h>, #include <asm/ioctls.h>; Darwin-specific libc/syscall behavior; compiler inline assembly and target ISA support.

## Integration Points

It integrates with Memcheck replacement allocators, syscall wrappers, client-request handling, stack unwinding, demangling, shadow-memory propagation, or platform filters according to the APIs it calls. The surrounding Valgrind test harness supplies compiler flags, runtime options, and expected-output comparison.

## Risks

Risks: allocator behavior and replacement-wrapper metadata must match the expected allocation family and block sizes; syscall errno, structure layout, and platform availability can vary; client-request arguments must describe the same bytes the later diagnostic relies on; compiler, target ISA, and optimization choices can change the exact instruction sequence; process/thread scheduling can affect ordering and output stability.

## Test and Build Signals

Build/test signals are successful compilation under the Valgrind testsuite, execution under Memcheck with the intended `.vgtest` options when present, and stderr/stdout matching the corresponding expected output after any listed filters. Meaningful failures are missing diagnostics, extra false positives, crashes inside Valgrind, or platform-gated compile failures.
