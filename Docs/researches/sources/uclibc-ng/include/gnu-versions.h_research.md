# Research: sources/uclibc-ng/include/gnu-versions.h

## Purpose
`gnu-versions.h` declares interface version macros for GNU library components that may be bundled in other packages. It lets external packages elide duplicate code when the libc-provided interface version matches.

## Important APIs/data structures
The header defines `_GNU_REGEX_INTERFACE_VERSION`, conditionally `_GNU_GLOB_INTERFACE_VERSION`, and `_GNU_GETOPT_INTERFACE_VERSION`. There are no functions or structs.

## Control flow
The header is a guarded macro table. Comments describe the expected external pattern: a package defines its own interface version, includes this header when using a GNU libc-compatible environment, and defines `ELIDE_CODE` if the versions match.

## Dependencies
There are no direct includes. `_GNU_GLOB_INTERFACE_VERSION` is gated by `__UCLIBC_HAS_GNU_GLOB__`, which must be supplied by prior configuration context if relevant.

## Integration points
Regex, glob, and getopt source copies in external packages or libc-adjacent code use these macros to determine whether they should compile their local implementation.

## Risks
The comments warn that changing these version values can imply a libc shared object major-version change. Removing the conditional glob macro would misrepresent configurations without GNU glob support.

## Test/build signals
Preprocessor tests should verify the expected macro values and the absence of `_GNU_GLOB_INTERFACE_VERSION` when GNU glob is disabled. Integration build signals include external GNU component copies correctly eliding or compiling based on the values.
