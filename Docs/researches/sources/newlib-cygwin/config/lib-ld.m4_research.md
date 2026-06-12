# Research: sources/newlib-cygwin/config/lib-ld.m4

## Purpose

`lib-ld.m4` provides gettext/lib-prefix linker discovery helpers isolated from libtool's own cache variables. It finds the linker used by the C compiler and determines whether it is GNU ld.

## Important APIs and Data Structures

- `AC_LIB_PROG_LD_GNU` sets `with_gnu_ld` from `acl_cv_prog_gnu_ld`.
- `AC_LIB_PROG_LD` finds and validates `LD`, honoring `--with-gnu-ld`.
- `acl_cv_path_LD` caches the linker path.
- `PATH_SEPARATOR` is detected for portable PATH scanning.

## Control Flow

`AC_LIB_PROG_LD` handles a user preference for GNU ld, requires compiler and host detection, and determines the path separator. With GCC, it asks `$CC -print-prog-name=ld`, canonicalizes absolute paths, and otherwise searches PATH for an acceptable linker matching the GNU/non-GNU preference. It errors if no linker is found, then calls `AC_LIB_PROG_LD_GNU`, which runs `$LD -v` and searches for GNU/BFD markers.

## Dependencies

The macros depend on `AC_PROG_CC`, `AC_CANONICAL_HOST`, shell PATH scanning, `egrep`, `sed`, and the C compiler's `-print-prog-name=ld` behavior.

## Integration Points

`lib-link.m4`, `ld-symbolic.m4`, and rpath configuration use `LD` and `with_gnu_ld` from these macros. Keeping cache names prefixed with `acl_` avoids collision with libtool probes in the same configure script.

## Risks

Parsing compiler and linker output is platform-sensitive, with special handling for MinGW carriage returns. A relative linker name from GCC forces PATH search and can choose a different linker than expected. The GNU ld check relies on `-v` output rather than a structured interface.

## Test and Build Signals

Configure should report the linker path and whether it is GNU ld. Downstream rpath and symbolic-linker probes should use the same `LD` value and avoid conflicts with libtool cache variables.
