# Research: sources/ninja/configure.py

## Purpose

`configure.py` generates Ninja's self-hosting `build.ninja` file and can bootstrap a Ninja binary without an existing Ninja executable. It is the Python build generator parallel to the CMake build.

## Important APIs and Data Structures

- `Platform` normalizes host/target platform names and answers feature questions such as Windows, ppoll, browse support, and rebuild-in-place.
- `Bootstrap` wraps `ninja_syntax.Writer` and executes build commands immediately during `--bootstrap`.
- Helper functions `src()`, `built()`, `doc()`, `cc()`, `cxx()`, and `binary()` generate build paths and rules.
- Generated rules include `cxx`, `ar`, `link`, optional `inline`, `re2c`, documentation, graph, doxygen, and configure regeneration.

## Control Flow

The script parses options, selects platform and host, opens `build.ninja`, emits variables and rules, detects compiler features, emits source object builds, creates `libninja` and `libninja-re2c`, links the main binary, optionally emits GoogleTest-based tests, ancillary benchmarks, docs, packaging, and default targets. In bootstrap mode, the wrapper executes enough commands to produce Ninja, then the script asks the new binary to rebuild.

## Dependencies

It depends on Python 3, `misc/ninja_syntax.py`, a C++17 compiler, ar/link tools, optional re2c, optional GoogleTest source directory, shell tools for docs/graphs, and platform-specific compiler conventions.

## Integration Points

This script is used by CI bootstrap jobs, AppVeyor, and developers who build Ninja without CMake. It must remain aligned with `CMakeLists.txt` for source lists and flags.

## Risks

The generator contains many platform-specific flag branches and can drift from CMake. Bootstrap command expansion is intentionally minimal and may fail for cases outside the self-build. Some dependency discovery, such as `re2c -V` parsing or Windows `path` scanning, is brittle.

## Test and Build Signals

Signals include `python3 configure.py --bootstrap`, successful second-stage rebuild, generated `build.ninja` regeneration when inputs change, `./ninja all`, optional `ninja_test` when GoogleTest is provided, and passing `misc/ninja_syntax_test.py` plus output tests in CI.
