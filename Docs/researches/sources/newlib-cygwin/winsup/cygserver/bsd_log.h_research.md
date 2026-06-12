# Research: sources/newlib-cygwin/winsup/cygserver/bsd_log.h

## Purpose
This header declares and macro-wraps cygserver logging and panic APIs for BSD-derived code. It provides simple `log`, `debug`, and `panic` call forms while preserving file and line context for debug and panic diagnostics.

## Important APIs/Data Structures
It declares global logging tunables `log_level`, `log_debug`, `log_syslog`, and `log_stderr`. Functions include `loginit`, `_vlog`, `_log`, `_vpanic`, and `_panic`. Macros include `vlog`, `log`, `_vdebug`, `_debug`, `vdebug`, `debug`, `vpanic`, and `panic`.

## Control Flow
There is no standalone runtime flow. The macros gate debug messages on `log_debug == TUN_TRUE`, pass file and line for debug/panic paths, and forward normal log messages without source location.

## Dependencies
The header includes `<sys/types.h>` and `<sys/syslog.h>`, and it relies on `tun_bool_t` being visible from `bsd_helper.h` or another prior include. It uses GNU variadic macro syntax with `##__VA_ARGS__`.

## Integration Points
This header is used by cygserver sources that need BSD-kernel-style logging calls. Implementations live in `bsd_log.cc` for outside-Cygwin builds.

## Risks
The header has an implicit ordering dependency on the declaration of `tun_bool_t`; including it without the helper definitions can fail. Macro names `log` and `panic` can collide with other APIs or local identifiers.

## Test/Build Signals
Successful cygserver compilation confirms include order and macro compatibility. Runtime validation comes from log messages appearing or being suppressed according to configured tunables.
