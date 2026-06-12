# Research: sources/musl/include/sched.h

## Purpose
Declares scheduler policy/affinity APIs, clone/unshare namespace flags, and CPU set manipulation macros. The file has 147 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Typedefs include `cpu_set_t`. Public records/enums include `sched_param`, `cpu_set_t`. Function declarations include `sched_get_priority_max`, `sched_get_priority_min`, `sched_getparam`, `sched_getscheduler`, `sched_rr_get_interval`, `sched_setparam`, `sched_setscheduler`, `sched_yield`, `clone`, `unshare`, `setns`, `int`, `void`, `__sched_cpucount`, `sched_getcpu`, `sched_getaffinity`, `sched_setaffinity`, `__REDIR`. Representative object-like macros/constants include `SCHED_OTHER`, `SCHED_FIFO`, `SCHED_RR`, `SCHED_BATCH`, `SCHED_IDLE`, `SCHED_DEADLINE`, `SCHED_RESET_ON_FORK`, `CSIGNAL`, `CLONE_NEWTIME`, `CLONE_VM`, `CLONE_FS`, `CLONE_FILES`, `CLONE_SIGHAND`, `CLONE_PIDFD`, `CLONE_PTRACE`, `CLONE_VFORK`, `CLONE_PARENT`, `CLONE_THREAD`, `CLONE_NEWNS`, `CLONE_SYSVSEM`, plus 8 more. Function-like macros include `CPU_SET_S`, `CPU_CLR_S`, `CPU_ISSET_S`, `CPU_AND_S`, `CPU_OR_S`, `CPU_XOR_S`, `CPU_COUNT_S`, `CPU_ZERO_S`, `CPU_EQUAL_S`, `CPU_ALLOC_SIZE`, `CPU_ALLOC`, `CPU_FREE`, `CPU_SET`, `CPU_CLR`, `CPU_ISSET`, `CPU_AND`, plus 5 more.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile. Several macros perform compile-time dispatch or expression rewriting rather than calling through an out-of-line function.

## Dependencies
Direct includes: `features.h`, `bits/alltypes.h`. `bits/alltypes.h` type requests: `struct_timespec`, `pid_t`, `time_t`, `size_t`. Conditional surfaces depend on `_GNU_SOURCE`, `__cplusplus`.

## Integration Points
Depends on `features.h`, `bits/alltypes.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
architecture-specific `bits/` dependencies mean sizes or numeric values must stay synchronized with the target ABI; feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/sched.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
