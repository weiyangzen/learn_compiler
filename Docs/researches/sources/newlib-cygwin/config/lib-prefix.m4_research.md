# Research: sources/newlib-cygwin/config/lib-prefix.m4

## Purpose

`lib-prefix.m4` provides helper macros for applying user-specified library installation prefixes to `CPPFLAGS` and `LDFLAGS`. It also computes the final configured prefix before Autoconf has fully expanded `prefix` and `exec_prefix`.

## Important APIs and Data Structures

- `AC_LIB_ARG_WITH` wraps `AC_ARG_WITH` compatibly across Autoconf versions.
- `AC_LIB_PREFIX` implements `--with-lib-prefix[=DIR]` and `--without-lib-prefix`.
- `AC_LIB_PREPARE_PREFIX` computes `acl_final_prefix` and `acl_final_exec_prefix`.
- `AC_LIB_WITH_FINAL_PREFIX([statement])` evaluates shell code with final prefix values.

## Control Flow

`AC_LIB_PREFIX` establishes default include and library directories from the final `includedir` and `libdir`, lets the user override them, and conditionally appends `-I` and `-L` flags. It avoids standard paths, duplicate flags, `/usr/local` defaults under GCC/Linux, and nonexistent directories. The prepare/evaluate helpers temporarily bind `prefix` and `exec_prefix` to their final values for correct directory expansion.

## Dependencies

The file depends on `AC_PROG_CC`, `AC_CANONICAL_HOST`, Autoconf prefix variables, and shell path tests. `lib-link.m4` requires these helpers.

## Integration Points

Library-discovery macros call these helpers before searching for installed dependencies. User-facing configure options from this file influence how iconv, intl, and other external libraries are found.

## Risks

Prefix expansion is subtle because Autoconf's `prefix` may still be `NONE` when macros run. Incorrect ordering can add literal `${prefix}` paths or duplicate flags. The Linux/GCC `/usr/local` suppression can hide a library that only exists there unless the user supplies a more specific option.

## Test and Build Signals

Configure logs and generated Makefiles should show additional `-I`/`-L` flags only when directories exist and are nonstandard. Builds using `--with-lib-prefix=DIR` should find headers and libraries under that prefix.
