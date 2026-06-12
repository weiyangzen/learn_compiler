# Research: sources/newlib-cygwin/winsup/acinclude.m4

## Purpose
This m4 file defines common configure-time substitutions for the Cygwin `winsup` subtree, primarily include paths for Cygwin and newlib headers.

## Important APIs/Data Structures
The main macro is `AC_CYGWIN_INCLUDES`. It initializes cached compiler variables, computes `cygwin_headers` and `newlib_headers` with `realdirpath`, builds `AM_CPPFLAGS`, and substitutes it with `AC_SUBST`. The file also substitutes `target_builddir` and `winsup_srcdir`.

## Control Flow
When `configure.ac` expands `AC_CYGWIN_INCLUDES`, it verifies the Cygwin include directory and newlib libc include directory exist, adds local and build include paths, then appends Cygwin and newlib headers with `-isystem`.

## Dependencies
The macro depends on a shell function named `realdirpath` being defined by the caller before expansion. It assumes the source layout has `winsup/cygwin/include` and `newlib/libc/include` relative to `winsup_srcdir`.

## Integration Points
`winsup/configure.ac` invokes `AC_CYGWIN_INCLUDES`, and generated Makefiles consume the substituted `AM_CPPFLAGS`. This is a key bridge from the source-tree layout to compilation flags.

## Risks
Because header paths are generated globally, incorrect `winsup_srcdir` or `target_builddir` values can poison every subdirectory build. The macro also modifies `AM_CPPFLAGS` directly, so subdirectory makefiles inherit these include semantics.

## Test/Build Signals
Configure should fail early with clear `AC_MSG_ERROR` messages if required include directories are missing. Successful configure output should contain substituted include paths in generated Makefiles.
