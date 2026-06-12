# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/winsup.h

Purpose: Acts as a central internal Cygwin header. It sets build feature macros, imports Windows headers through `winlean.h`, defines runtime attributes/helpers, and declares broad initialization, process, path, time, console, debug, mmap, and utility APIs.

Important APIs/data structures: It defines `__INSIDE_CYGWIN__`, no-copy section attributes, `EXPORT_ALIAS`, Windows target version macros, `_GNU_SOURCE`, `CYG_MAX_PATH`, `NT_MAX_PATH`, wide-string macros, case-folding arrays, `HEAP_NOTHEAP`, `IMPLEMENT_STATUS_FLAG`, path separator/absolute-path macros, `SIGTOMASK`, fatal/debug helpers, initialization declarations (`dll_crt0`, `dll_crt0_1`, `dll_dllcrt0`), exit and preload hooks, path/stat/unlink helpers, time conversion helpers, console initialization, small printf functions, and `mmap_region_status`.

Control flow: The header itself has mostly macros and declarations. Inline helpers classify paths, convert large integers, optionally flush file buffers, and clear impersonation token state. Runtime control enters through declared initialization and utility functions implemented elsewhere.

Dependencies: Includes `config.h`, Cygwin sys headers, `winlean.h`, `wincap.h`, `debug.h`, and `<wchar.h>` under C++. It references many Cygwin classes such as `per_process` and `path_conv`.

Integration points: This is included by most Cygwin internal source files and establishes compile environment, Windows API policy, runtime startup API, memory/path/time/security helper declarations, and macro conventions.

Risks: Because it is central, macro changes have wide blast radius. `NT_MAX_PATH` and path classification macros encode important path semantics. Section attributes and export aliases affect binary layout/linking. Including too much or changing order can expose Windows macro conflicts.

Test/build signals: Full Cygwin build is the primary signal. Focused signals include startup/linkage, path absolute checks, time conversion, stat/unlink callers, fatal/debug paths, no-copy section placement, and compile behavior after Windows SDK changes.
