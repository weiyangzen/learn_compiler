# Research: sources/newlib-cygwin/winsup/cygwin/times.cc

## Purpose
This file implements POSIX/BSD time-related system calls and Cygwin internal time conversion helpers. It bridges Windows FILETIME/system time, NT process times, Cygwin clock providers, and POSIX `timeval`, `timespec`, `time_t`, `clock_t`, and file timestamp APIs.

## Important APIs/data structures
- Exported APIs include `times`, `settimeofday`, `stime`, `timezone`, `gettimeofday`, `time`, `utimes`, `lutimes`, `futimens`, `futimes`, `utime`, `ftime`, `clock_gettime`, `clock_settime`, `clock_getres`, `clock_setres`, `clock_getcpuclockid`, and `timespec_get`.
- Internal helpers include `get_system_time`, `__to_clock_t`, `totimeval`, `timespec_to_filetime`, `timeval_to_filetime`, `timeval_to_ms`, `to_time_t`, `to_timestruc_t`, `time_as_timestruc_t`, `time_t_to_timeval`, `timeval_to_timespec`, and `utimens_worker`.
- Uses `SYSTEM_TIMEOFDAY_INFORMATION`, `KERNEL_USER_TIMES`, `LARGE_INTEGER`, `struct timeval`, `struct timespec`, and `struct tms`.

## Control flow
- `times` lazily queries boot time, queries process kernel/user times, gets current precise system time, computes uptime ticks, and optionally fills the caller's `tms` including child rusage converted through FILETIME helpers.
- `settimeofday` validates microseconds, converts POSIX seconds to UTC `SYSTEMTIME` via `gmtime`, calls `SetSystemTime`, and maps failure to `EPERM`.
- `gettimeofday` reads `CLOCK_REALTIME` through Cygwin's `get_clock`, fills `timeval`, and optionally initializes timezone globals once with `tzset`.
- Conversion helpers translate between Windows 1601-based 100 ns timestamps and Unix 1970-based seconds/nanoseconds/microseconds using `FACTOR`, `NS100PERSEC`, `USPERSEC`, and `NSPERSEC`.
- `utimens_worker` resolves a path or fd-backed path, tries to reuse an open descriptor with write-attributes access, otherwise builds an fhandler, calls `fh->utimens`, and deletes temporary handlers.
- Clock APIs delegate to `clk_t` implementations returned by `get_clock`, while `clock_settime` only permits realtime/coarse realtime and forwards to `settimeofday`.

## Dependencies
- Depends on Cygwin path/fhandler/dtable/cygheap/pinfo/thread/TLS headers and the clock subsystem.
- Uses NT APIs `NtQuerySystemInformation` and `NtQueryInformationProcess`, Win32 `GetSystemTimePreciseAsFileTime` and `SetSystemTime`, plus Cygwin SEH-style `__try`/`__except`.
- File timestamp operations depend on `path_conv`, `cygheap_fdenum`, `cygheap_fdget`, `build_fh_pc`, and fhandler `utimens`.

## Integration points
- Provides libc/syscall-facing time APIs and aliases (`EXPORT_ALIAS`) for compatibility.
- Supplies conversion helpers used by other Cygwin subsystems that need FILETIME, timeval, timespec, and millisecond wait conversions.
- Integrates with global timezone state from the tzcode wrapper through `tzset`, `_timezone`, and `_daylight`.
- CPU clock IDs returned by `clock_getcpuclockid` are consumed by the clock subsystem and pthread clock APIs.

## Risks
- `gettimeofday` has a FIXME noting timezone initialization is not thread-safe; the static `tzflag` can race.
- `settimeofday` dereferences `tv` before checking for null inside `__try`; invalid pointers are handled, but null behavior depends on exception handling.
- Conversions multiply seconds by 100 ns or microsecond factors; very large `time_t` values can overflow `LARGE_INTEGER`.
- `timeval_to_ms` treats zero timeout as `INFINITE`, which is a Cygwin-internal convention that callers must understand.
- `utimens_worker` matching an existing descriptor by native path and access flags can behave differently from opening by path when symlinks, case sensitivity, or special fhandlers are involved.

## Test/build signals
- Build should verify Windows precise time APIs and NT information classes are available.
- Tests should cover `times(NULL)`, invalid buffers, child rusage accounting, realtime clock get/set error paths, timezone output formatting, FILETIME epoch conversions, `utimes`/`lutimes` symlink behavior, `futimens` with and without write-attribute access, and invalid `clockid_t` handling.
