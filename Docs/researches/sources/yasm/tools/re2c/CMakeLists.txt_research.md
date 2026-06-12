# Research: sources/yasm/tools/re2c/CMakeLists.txt

## Purpose
This CMake file defines the `re2c` executable used by the Yasm build as an internal scanner-generator utility.

## Important APIs/Data Structures
- `add_executable(re2c ...)` lists the C translation units: `main.c`, `code.c`, `dfa.c`, `parser.c`, `actions.c`, `scanner.c`, `mbo_getopt.c`, `substr.c`, and `translate.c`.

## Control Flow
CMake consumes this file during configuration and builds all listed sources into a single executable. No install or test rule is defined here.

## Dependencies
The executable depends on the local headers in `tools/re2c` and standard C library facilities. It also depends on generated/static `scanner.c` and `parser.c` being present in the source tree.

## Integration Points
This is the CMake-side equivalent of `Makefile.inc` for building the embedded re2c tool. The resulting executable feeds generated scanner code into other Yasm build steps.

## Risks
The CMake list must stay aligned with `Makefile.inc`; missing a source can produce link errors or divergent behavior between build systems. There is no explicit generated-file dependency for rebuilding `scanner.c` from `scanner.re`.

## Test/Build Signals
A successful CMake build of target `re2c` validates that all listed C files compile and link together. Functional signals require running the tool on a `.re` input.
