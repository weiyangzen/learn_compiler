# Research: sources/newlib-cygwin/winsup/cygwin/resource.cc

## Purpose

`resource.cc` implements `getrusage`, `getrlimit`, `setrlimit`, process resource accounting helpers, and Windows job-object backed resource limits for Cygwin. It also provides stack-limit helpers used by pthread creation.

## Important APIs/Data Structures

Public or cross-file APIs include `add_rusage`, `fill_rusage`, `getrusage`, `get_rlimit_stack`, `child_info::collect_process_rlimits`, `child_info::inherit_process_rlimits`, `setup_user_rlimits`, `getrlimit`, and `setrlimit`.

Important data structures are POSIX `rusage` and `rlimit`, `KERNEL_USER_TIMES`, `VM_COUNTERS`, `JOBOBJECT_EXTENDED_LIMIT_INFORMATION`, the static `rlimit_stack`, and job names built by `job_shared_name` for soft/hard and per-user/per-process limits.

## Control Flow

`fill_rusage` queries process CPU times and VM counters, then fills user time, system time, max RSS, and major fault count. `getrusage` returns current-process usage or accumulated child usage from `myself`.

Stack limits are stored in `rlimit_stack` behind a `muto`; the default soft value is lazily read from the executable PE header and adjusted for guard pages. `get_rlimit_stack` converts unlimited or too-small values to practical pthread stack sizes.

Address-space and process-count limits are represented by Windows job objects. Get helpers open named jobs and read memory or active-process flags. Set helpers create/open named jobs, set limit fields, and assign the current process to the job if needed. Fork/exec child info collects and reapplies per-process address-space limits.

`getrlimit` returns supported resources, with unsupported CPU/FSIZE/DATA left as infinity. `setrlimit` first reads old limits, rejects soft-over-hard and unauthorized hard-limit increases, then applies AS, NPROC, CORE, NOFILE, or STACK changes.

## Dependencies

This file depends on Cygwin process state (`myself`, `child_info`, `cygheap`), pthread stack constants, token/admin checks, shared/session object directories, NT process and job APIs, Windows capability helpers for page/guard sizes, and fd-table resizing for `RLIMIT_NOFILE`.

## Integration Points

`pinfo.cc` calls `fill_rusage` and `add_rusage` during process exit. Fork/exec paths use `child_info` methods to transfer address-space limits. Pthread creation uses `get_rlimit_stack`. Process startup can call `setup_user_rlimits` to join per-user job objects and detect foreign job constraints.

## Risks

Windows job-object semantics do not exactly match Unix rlimits. Assigning a process to jobs can fail under foreign jobs or insufficient breakaway permissions. Some resources are accepted but effectively unsupported. Hard-limit increases depend on administrator SID membership. Stack defaults depend on PE header data and guard-page adjustment.

## Test/Build Signals

Tests should cover `getrusage` for self and children, default `getrlimit` values, stack limit changes reflected in pthread stack sizing, `RLIMIT_NOFILE` resizing, `RLIMIT_CORE` storage, `RLIMIT_AS` job limits, `RLIMIT_NPROC` per-user limits, permission failure for hard-limit increases, and fork/exec inheritance of address-space limits. Build signals require NT job-object declarations and Cygwin process headers.
