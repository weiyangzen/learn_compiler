# Research: sources/meson/mesonbuild/dependencies/misc.py

## Purpose

`misc.py` contains detection logic for many small or cross-cutting dependencies that do not warrant separate modules: NetCDF, atomic, dl, OpenMP, threads, BlocksRuntime, pcap, cups, libwmf, libgcrypt, gpgme, shaderc, curses, iconv, intl, OpenSSL, and ObjFW.

## Important APIs/Data Structures

- `netcdf_factory()`, `curses_factory()`, and `shaderc_factory()` implement package-specific candidate lists.
- Builtin/system pairs such as `AtomicBuiltinDependency` and `AtomicSystemDependency`, `DlBuiltinDependency` and `DlSystemDependency`, `Iconv*`, and `Intl*` distinguish functions available in libc from functions requiring a library.
- `OpenMPDependency` maps `_OPENMP` date macros to OpenMP version strings and asks compilers for OpenMP flags.
- `CursesConfigToolDependency` and `CursesSystemDependency` cover config-tool and manual curses detection.
- `OpensslSystemDependency` detects headers, versions, libssl/libcrypto relationships, thread dependencies, and `dl` additions for static crypto.
- Final `packages[...]` registrations expose all factories and concrete dependency classes.

## Control Flow

Factories choose candidates based on language, method, platform, and `static` preference. NetCDF maps Fortran to `netcdf-fortran`; shaderc orders pkg-config names differently for static and shared preferences; curses tries several pkg-config names and skips config-tool/system methods on Windows.

Simple builtin/system classes compile or link small probes. OpenMP gets compiler-provided compile and link flags, reads `_OPENMP`, maps it to a known version, and verifies `omp.h` or `omp_lib.h`. Threads simply reports compiler thread flags or no args for languages without a C-like compiler. Blocks adds `-fblocks` and `-lBlocksRuntime` outside Darwin, checks headers/libraries, and compiles a block literal.

Config-tool wrappers call their tools for cflags/libs and sometimes version output. `PcapDependencyConfigTool` can compute `pcap_lib_version()` when not cross-compiling. `CursesSystemDependency` loops over library/header pairs, records ncurses or pdcurses versions from defines, and applies version requirements when possible.

OpenSSL first validates `openssl/ssl.h`, derives version from OpenSSL 3 string or legacy hex number, then either combines `libssl` and `libcrypto` for `openssl` or finds the requested component. Static `libssl` depends on `libcrypto`; static `libcrypto` may add threads and `dl`.

## Dependencies

The module depends heavily on compiler feature tests (`has_header`, `has_function`, `links`, `get_define`, `find_library`, OpenMP/thread flag providers), Meson version comparison, CMake/pkg-config/config-tool backends, option state for static preference, and package registry mutation.

## Integration Points

These registrations back many common `dependency()` calls. Some dependencies, such as `threads`, are used as subdependencies by other modules. OpenSSL factories provide distinct `openssl`, `libssl`, and `libcrypto` behavior while sharing one system class. Config-tool wrappers integrate legacy ecosystem tools into Meson's standard dependency object shape.

## Risks

The module has many platform heuristics. OpenMP version mapping must track new `_OPENMP` macro values. OpenSSL legacy version parsing is bit-manipulation-sensitive and component dependencies differ for static builds. Curses version detection is incomplete for non-ncurses implementations. pcap runtime version detection is disabled for cross builds. `BlocksDependency` checks `has_header()` in a boolean context even though compiler APIs often return tuples, so behavior relies on truthiness conventions. Some factories mutate or rely on kwargs and options in subtle ways.

## Test/Build Signals

Signals include builtin-versus-library fallbacks for atomic, dl, iconv, and intl; OpenMP flags and version detection across compilers; curses detection through pkg-config, config tools, and manual probing; shaderc static/shared selection; OpenSSL 1.x and 3.x version detection plus static transitive deps; and cross-build behavior for pcap. Build failures usually show as missing headers, missing link flags, or incorrect static transitive libraries.
