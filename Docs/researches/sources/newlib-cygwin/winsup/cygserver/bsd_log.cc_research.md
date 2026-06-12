# Research: sources/newlib-cygwin/winsup/cygserver/bsd_log.cc

## Purpose
This source implements cygserver logging, debug logging, and panic handling for code compiled outside the Cygwin DLL. It routes messages to syslog, stderr, or both according to tunables and command-line options.

## Important APIs/Data Structures
Global tunables are `log_level`, `log_debug`, `log_syslog`, and `log_stderr`. `loginit` initializes those globals and the stderr critical section. `_vlog` formats and emits a message. `_log` is the variadic wrapper. `_vpanic` logs at `LOG_EMERG` and exits, while `_panic` is its variadic wrapper.

## Control Flow
`loginit` fills unset logging options from `TUNABLE_BOOL_FETCH` and `TUNABLE_INT_FETCH`, applies defaults, and initializes a `CRITICAL_SECTION`. `_vlog` filters by debug flag and log level, prefixes messages with `cygserver:`, optionally adds file and line details for debug logging, sends non-debug messages to syslog if enabled, and writes to stderr under the critical section when requested or when the level is debug. Panic wrappers call `_vlog` and terminate with `exit(1)`.

## Dependencies
The file is compiled only under `__OUTSIDE_CYGWIN__`. It depends on `woutsup.h`, Windows critical sections, `<sys/syslog.h>` levels through included headers, `syslog`, `basename`, `stpcpy`, `snprintf`, `vsnprintf`, and tunable-fetch macros.

## Integration Points
`bsd_log.h` exposes macros used throughout cygserver and BSD helper code. `bsd_helper.cc` and other cygserver modules call `log`, `debug`, and `panic` through this implementation when building the standalone server.

## Risks
`_log` and `_panic` call `va_start` but do not call `va_end`, which is usually harmless on many ABIs but not ideal C/C++ varargs hygiene. `_vlog` uses a fixed 16 KiB buffer and casts away const for `basename`. Logging before `loginit` lazily initializes the critical section only on the stderr/debug path.

## Test/Build Signals
Build success requires the outside-Cygwin server environment. Runtime signals include correct log filtering by `kern.log.*` tunables, serialized stderr output, and process termination after `panic`.
