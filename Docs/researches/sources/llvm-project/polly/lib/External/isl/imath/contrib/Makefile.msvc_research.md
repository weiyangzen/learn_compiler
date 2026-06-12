# Research: sources/llvm-project/polly/lib/External/isl/imath/contrib/Makefile.msvc

## Purpose
This makefile provides a Microsoft Visual C++/nmake build path for the upstream imath library and selected examples/tests.

## Important APIs/data structures
It defines `CC=cl.exe`, `LD=link.exe`, `CFLAGS`, `LDFLAGS`, debug/release flag variants, `USE_LONG_LONG`, `TARGETS`, `HDRS`, `SRCS`, `OBJS`, and `EXAMPLES`. Targets include `all`, `objs`, `examples`, individual `.exe` link targets, `test`, and `clean`.

## Control flow
Source files compile from `.c` to `.obj`. `all` builds objects, examples, and tests. Example link rules move the per-example object into the examples directory before linking. The `test` target only builds test executables because Unix shell test scripts are not usable directly under Visual Studio nmake.

## Dependencies
It depends on Visual Studio 2005-era tools, Windows command syntax, and imath source layout.

## Integration points
This file is mirrored upstream metadata for Windows standalone imath builds. Polly's normal Windows build uses CMake rather than this makefile.

## Risks
The file targets old compiler/toolchain assumptions and may not match modern MSVC warning or runtime behavior. Manual tests are required after build.

## Test/build signals
Successful `nmake /f Makefile.msvc` and manual execution of built tests/examples are the intended signals. Polly's CMake MSVC build is the more relevant bundled-build signal.
