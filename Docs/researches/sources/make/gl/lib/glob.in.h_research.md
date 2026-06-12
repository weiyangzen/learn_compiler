# Research: sources/make/gl/lib/glob.in.h

## Purpose
Template/header for the vendored GNU/POSIX `glob` API used by GNU Make and gnulib-generated builds.

## Important APIs/data structures
Defines glob flags (`GLOB_ERR`, `GLOB_MARK`, `GLOB_NOSORT`, `GLOB_DOOFFS`, `GLOB_NOCHECK`, `GLOB_APPEND`, `GLOB_NOESCAPE`, `GLOB_PERIOD`, GNU extensions such as `GLOB_BRACE`, `GLOB_TILDE`, and `GLOB_ONLYDIR`), error codes, `glob_t`, optional `glob64_t`, `glob`, `globfree`, and `glob_pattern_p` prototypes.

## Control flow
The header is guarded, provides C++ linkage, conditionally exposes GNU/BSD extensions based on feature-test macros, and remaps to 64-bit variants for certain large-file configurations.

## Dependencies
Depends on `<stddef.h>`, forward declarations of `struct stat`/`stat64`, directory entry types, and platform macros such as `MK_OS_VMS`.

## Integration points
Pairs with `glob.c` and provides the ABI contract used by GNU Make code and gnulib consumers in this tree.

## Risks
Struct layout and flag values are ABI-sensitive.  Large-file remapping and GNU-extension visibility can create compile or link mismatches if source feature macros differ between objects.

## Test/build signals
Compilation of `glob.c` and callers validates prototypes.  ABI-sensitive tests should check `glob_t` fields, alternate directory callbacks, and large-file symbol mapping where enabled.
