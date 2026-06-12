# Research: sources/newlib-cygwin/config/extensions.m4

## Purpose
`config/extensions.m4` supplies `AC_USE_SYSTEM_EXTENSIONS` for Autoconf versions that do not already provide it, enabling common OS extension namespaces before headers are tested.

## Important APIs/data structures
The main macro is `AC_USE_SYSTEM_EXTENSIONS`. It defines feature-test macros such as `_GNU_SOURCE`, `__EXTENSIONS__`, `_POSIX_PTHREAD_SEMANTICS`, `_TANDEM_SOURCE`, `_ALL_SOURCE`, and related platform selectors through `AC_DEFINE`.

## Control flow
For newer Autoconf, `m4_version_prereq` can avoid redefining the macro. Otherwise the macro arranges prerequisite header checks and emits preprocessor definitions that unlock non-strict ISO/POSIX interfaces on supported systems.

## Dependencies
It depends on Autoconf's m4 layer and generated config headers. It interacts indirectly with system C library headers that hide declarations unless feature-test macros are set.

## Integration points
Configure scripts invoke this before function/header probes so later checks and compiled sources see the same extension namespace.

## Risks
Changing feature-test macros can alter visible APIs and structure definitions. The fallback must remain compatible with the Autoconf version used to regenerate configure scripts.

## Test/build signals
Generated `config.h` should contain the extension defines. Build failures from missing GNU, Solaris, AIX, or other extension declarations often point to this macro not being invoked early enough.
