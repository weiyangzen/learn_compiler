# Research: sources/newlib-cygwin/config/no-executables.m4

## Purpose

`no-executables.m4` supports configuring GCC support libraries before the toolchain can link executables. It defers the no-link decision to configure runtime and blocks link tests once linking is known to be unavailable.

## Important APIs and Data Structures

- `GCC_NO_EXECUTABLES` overrides selected Autoconf internals once.
- `GCC_TRY_COMPILE_OR_LINK(includes, body, action-if-true, action-if-false)` chooses compile tests when linking is disabled and link tests otherwise.
- Key state includes `gcc_no_link`, `cross_compiling`, and `EXEEXT`.

## Control Flow

The macro overrides `_AC_COMPILER_EXEEXT` so configure first attempts a link. On failure it sets `gcc_no_link=yes`, forces `cross_compiling=yes`, and clears `EXEEXT`; on success it falls back to Autoconf's normal executable-extension logic. It also overrides `AC_LINK_IFELSE` to error after no-link mode is active, and provides a default `AC_FUNC_MMAP` cache value to avoid an unsafe link test.

## Dependencies

It depends on Autoconf internals such as `_AC_COMPILER_EXEEXT`, `AC_LINK_IFELSE`, `AC_FUNC_MMAP`, `AC_TRY_EVAL(ac_link)`, and m4 diversion. It is tightly coupled to GCC's configure needs.

## Integration Points

Support libraries use this before probes that would otherwise require a complete linker/runtime. Other macros can use `GCC_TRY_COMPILE_OR_LINK` to retain the strongest available test without breaking no-executable configurations.

## Risks

This file deliberately overrides Autoconf internals, so Autoconf version changes can break behavior. Any macro that performs a raw link test after `gcc_no_link=yes` will produce a hard configure error. Compile-only fallbacks can over-accept features that fail at link time.

## Test and Build Signals

A bootstrap stage without linkable executables should configure without running arbitrary link tests, with `cross_compiling=yes` set. A normal build should still use standard link tests and executable-extension detection.
