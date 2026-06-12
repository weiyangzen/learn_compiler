# Research: sources/newlib-cygwin/winsup/cygwin/globals.cc

## Purpose
Defines Cygwin DLL global variables and constant Unicode strings shared across runtime subsystems. It centralizes process handles, initialization flags, environment-derived options, argv/environ state, per-process user data, and common NT path constants.

## Important APIs/Data Structures
Important globals include `hMainThread`, `hProcToken`, `hProcImpToken`, `cygwin_hmodule`, `hntdll`, `exit_state`, `allow_glob`, `ignore_case_with_glob`, `pipe_byte`, `allow_winsymlinks`, `__isthreaded`, `__argc`, `__argv`, `_main_tls`, `cygwin_finished_initializing`, and `__in_forkee`. It defines many `UNICODE_STRING` constants such as `ro_u_ntfs`, `ro_u_natp`, `ro_u_pipedir`, and `ro_u_null`, plus `__cygwin_user_data`.

## Control Flow
There is no runtime control flow beyond static initialization. The file uses `NO_GLOBALS_H` to own definitions instead of declarations and uses an `extern "C"` block for C ABI global names.

## Dependencies
It depends on core Cygwin headers (`winsup.h`, TLS, per-process, thread), malloc APIs, and Cygwin version macros. `__cygwin_user_data` references allocator functions, C++ allocation hooks, thread interface storage, and `_GLOBAL_REENT`.

## Integration Points
Nearly every runtime subsystem reads these globals through generated declarations. `glob.cc` reads `ignore_case_with_glob`; fork code updates `__in_forkee`; startup code fills argv/environ and per-process fields; path/filesystem code uses the read-only `UNICODE_STRING` constants.

## Risks
Changing storage class, `NO_COPY`, or const placement can break fork-copy semantics or runtime ABI expectations. The read-only Unicode strings are intentionally declared non-const to callers but placed in const storage here. `__cygwin_user_data` layout must stay compatible with CRT startup expectations.

## Test/Build Signals
Build signals include successful linking of the Cygwin DLL with one definition of each global and generated `globals.h` declarations matching this file. Runtime signals include process startup, fork, glob, path conversion, and environment option tests.
