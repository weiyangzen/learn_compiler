# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/child_info.h

## Purpose

`child_info.h` declares the shared process-startup records used by Cygwin exec, spawn, and fork paths to pass state between parent and child processes.

## Important APIs/Data Structures

- Enums `child_info_types` and `child_status` classify child startup mode and flags.
- `child_info` is the base compatibility-sensitive record with handles, cygheap pointers, process IDs, retry state, signal mask, and resource limits.
- `child_info_fork` extends it with fork synchronization, jump buffer, and stack metadata.
- `child_info_spawn` extends it with exec/spawn synchronization handles, child pid, stdio descriptors, and `cygheap_exec_info`.
- Extern globals expose `child_proc_info`, `spawn_info`, `fork_info`, and `ch_spawn`.

## Control Flow

The header itself only declares methods, but its structure describes the startup handoff flow: parent initializes a mode-specific child info record, child synchronizes through handles such as `subproc_ready`, fork uses `handle_fork()` and `jmp_buf`, spawn/exec use `handle_spawn()`, and cleanup/postfork helpers transfer or close process-pipe handles.

## Dependencies

The header depends on `setjmp.h`, `pinfo.h`, Windows handle and DWORD types, Cygwin heap/process types, `sigset_t`, and resource-limit structures.

## Integration Points

This is central to Cygwin process creation. Comments warn that the `child_info` class layout is checksummed for cross-version compatibility, so exec/fork/spawn code and child startup code must agree exactly on this ABI.

## Risks

Any layout change can break parent-child compatibility and requires magic/checksum updates. Handle inheritance and cleanup errors can leak handles or break synchronization. Fork stack metadata must match Windows thread stack layout. Shared globals make mode detection sensitive during early process startup.

## Test/Build Signals

Build signals include all exec, spawn, fork, resource, and pinfo users compiling against the declarations. Runtime tests should cover fork, exec, spawn, cygwin-to-cygwin exec, non-Cygwin child startup, Ctrl-C propagation, silent failure mode, resource-limit inheritance, and mixed-version compatibility checks.
