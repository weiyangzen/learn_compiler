# Research: sources/newlib-cygwin/newlib/libm/mathfp/Makefile.inc

## Purpose
This make fragment enumerates the legacy `mathfp` libm sources, float sources, generated documentation inputs, and chapter files that are folded into the newlib libm build. It is the build integration surface for the older mathfp implementation family rather than a numerical algorithm itself.

## Important APIs/Data Structures
- `%C%_src` lists double-precision and wrapper C sources for the mathfp archive.
- `%C%_fsrc` lists float-precision sources and float wrappers.
- `libm_a_SOURCES` appends both source lists to the libm archive build.
- `LIBM_CHEWOUT_FILES` and `LIBM_CHAPTERS` register generated documentation artifacts.

## Control Flow
There is no runtime control flow. The make include expands source-list variables, adds them to `libm_a_SOURCES`, and exposes documentation targets to the surrounding build system.

## Dependencies
- Depends on Automake-style `%C%` and `%D%` substitution from the including makefile.
- References 94 C source entries and 28 `.def` documentation entries in the `mathfp` directory.

## Integration Points
- Integrated by the parent newlib libm makefiles to decide which `mathfp` objects are compiled into `libm.a`.
- The listed documentation files feed newlib's libm manual generation.

## Risks
- Source-list drift can silently omit an implementation from the archive or leave stale generated documentation references.
- Duplicate or mismatched float/double entries can create ABI gaps between precision variants.
- Because this file is declarative, errors are usually caught only during configure/build or documentation generation.

## Test/Build Signals
- A full newlib libm build should compile every entry in `%C%_src` and `%C%_fsrc`.
- Documentation generation should resolve every file named in `LIBM_CHEWOUT_FILES` and `LIBM_CHAPTERS`.
