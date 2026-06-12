# Research: sources/yasm/config/config.rpath

## Purpose
`config.rpath` is an Autotools helper script, derived from GNU libtool/gettext infrastructure, that computes host-specific variables for runtime library search path handling. It is used during configure-time portability setup rather than during normal Yasm assembly execution.

## Important APIs/Data Structures
The script is shell-based and communicates through emitted shell variable assignments. Important variables include `libext`, `shrext`, `host_cpu`, `host_vendor`, `host_os`, `wl`, `hardcode_libdir_flag_spec`, `hardcode_libdir_separator`, `hardcode_direct`, `hardcode_minus_L`, and `ld_shlibs`. It also consumes caller-provided environment such as `CC`, `GCC`, `LDFLAGS`, `LD`, and `with_gnu_ld`.

## Control Flow
The script parses the canonical host triplet, identifies the compiler basename while skipping wrappers such as `ccache` and `distcc`, selects the linker option prefix (`wl`) by compiler and OS, then branches heavily on `host_os` and linker type. GNU ld paths set `-rpath` style defaults first and then override or disable shared-library support for specific systems. Later portions of the script continue the same case-dispatch pattern to decide hardcoding behavior.

## Dependencies
It depends on POSIX shell tools including `sed`, `grep`, `echo`, and the configured compiler/linker commands. The logic is imported from libtool macros, so its behavior is tied to old Autoconf/libtool conventions.

## Integration Points
This file is consumed by generated configure logic for gettext/libtool-style runtime path configuration. It supports the broader `configure.ac` build system and affects platforms where shared libraries or internationalization libraries need runtime lookup paths.

## Risks
The largest risk is stale platform logic: many OS branches are historical and may not match modern toolchains. Some checks execute `$CC -V` or `$LD --help`, so unusual compiler drivers can produce misleading results. Shell quoting is conservative but still assumes traditional Autoconf inputs.

## Test/Build Signals
A successful `./configure` on shared-library platforms should complete without rpath-related warnings or broken linker flags in generated makefiles. Cross-platform validation requires configure runs on GNU/Linux, Windows-like hosts, BSD, Solaris/AIX-style systems, and at least one non-GNU linker path.
