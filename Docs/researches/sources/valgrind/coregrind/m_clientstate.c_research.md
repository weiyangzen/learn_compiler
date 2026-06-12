# Research: sources/valgrind/coregrind/m_clientstate.c

## Purpose
This file defines global state describing the client process as seen by Valgrind. It is a storage home for address-space bounds, startup arguments, file descriptors, resource limits, known client symbol addresses, and small platform-specific process flags.

## Important APIs and Data Structures
- It exports data symbols rather than functions.
- Stack and heap globals include `VG_(clstk_start_base)`, `VG_(clstk_end)`, `VG_(clstk_id)`, `VG_(clstk_max_size)`, `VG_(brk_base)`, and `VG_(brk_limit)`.
- Argument globals include `VG_(args_for_client)`, `VG_(args_for_valgrind)`, `VG_(args_for_valgrind_noexecpass)`, `VG_(args_the_exename)`, and `VG_(resolved_exename)`.
- File descriptor globals include `VG_(cl_exec_fd)`, `VG_(cl_cmdline_fd)`, `VG_(cl_auxv_fd)`, and Solaris `VG_(cl_psinfo_fd)`.
- Client limits and discovered addresses include `VG_(client_rlimit_data)`, `VG_(client_rlimit_stack)`, `VG_(client_freeres_wrapper)`, `VG_(client__dl_sysinfo_int80)`, `VG_(client__stack_cache_actsize__addr)`, and `VG_(client__gnu_get_libc_version_addr)`.

## Control Flow
- There is no active control flow in this file. Other startup and runtime modules populate these globals as client initialization proceeds.
- The variables start in safe zero, null, or invalid-fd states so initialization code can detect unset values.
- Argument vectors are allocated elsewhere in the core arena and intentionally live for the process lifetime.

## Dependencies
- Includes basics, thread-state definitions, VKI types, XArray, and the public client-state declarations.
- Platform-specific globals are guarded for Solaris and FreeBSD.

## Integration Points
- `m_commandline.c` fills the argument arrays and executable name.
- Client image setup code fills stack, auxv, brk, executable fd, and resource-limit information.
- Coredump writers read client auxv, executable names, arguments, stack addresses, and thread/process metadata from this state.
- Stacktrace and debuginfo code can use discovered client helper addresses for better diagnostics.

## Risks
- These are global mutable process-lifetime values, so initialization order matters.
- Many users assume pointers remain valid indefinitely; premature freeing or arena changes would break that contract.
- Platform-specific fields can silently be unavailable on other targets and must stay behind guards.

## Test and Build Signals
- Startup tests should verify argument splitting, client executable resolution, stack/brk setup, and fake `/proc` fd creation.
- Coredump and stacktrace tests indirectly validate that these globals are populated consistently.
- Cross-platform builds catch incorrect references to guarded Solaris or FreeBSD fields.
