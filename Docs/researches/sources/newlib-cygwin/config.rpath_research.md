# Research: sources/newlib-cygwin/config.rpath

## Purpose
`config.rpath` prints shell variable assignments describing how a host linker encodes runtime library search paths. It is derived from libtool logic and supports packages that need portable rpath handling without invoking full libtool.

## Important APIs/data structures
The input API is one canonical host specification argument, with environment supplied by the caller: `CC`, `GCC`, `LDFLAGS`, `LD`, and `with_gnu_ld`. Key output variables include `wl`, `libext`, `shrext`, `hardcode_libdir_flag_spec`, `hardcode_libdir_separator`, `hardcode_direct`, `hardcode_minus_L`, and `ld_shlibs`.

## Control flow
The script splits the host into CPU, vendor, and OS, chooses the compiler-to-linker option prefix, decides whether GNU ld or platform ld rules apply, and then uses host-specific `case` branches to set hardcoding behavior. Some branches compile a tiny program to inspect platform library paths, notably AIX.

## Dependencies
It depends on portable shell tools, the compiler and linker named in the environment, `grep`, `egrep`, `sed`, and platform tools such as `dump` on AIX.

## Integration points
Configure scripts source or execute this helper to set rpath-related make variables. The resulting runtime library path behavior feeds top-level link flags and installed-program execution.

## Risks
The file carries old libtool platform knowledge. New linker modes or operating systems may require updates, and some probes depend on executing host tools during configure.

## Test/build signals
Signals are configure logs showing expected rpath variables and successful execution of freshly linked shared-library users. Linker errors around `-rpath`, `-R`, `-blibpath`, or missing shared libraries indicate mismatched detection.
