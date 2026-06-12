# Research: sources/llvm-project/openmp/runtime/README.txt

## Purpose
This text file documents how to build/read runtime documentation, points readers to current build instructions, and records supported runtime architectures/configurations.

## Important APIs/Data Structures
- Documentation paths such as `doc/doxygen/config` and generated HTML output.
- Supported architecture/configuration tables for the LLVM OpenMP runtime.
- Historical compiler/platform support notes.

## Control Flow
Readers use it as a static guide: build Doxygen documentation when needed, then consult the OpenMP website for actual build steps and the included tables for platform support context.

## Dependencies
The file is consumed by the runtime build/documentation tooling rather than compiled directly. Its meaning depends on CMake rules in `runtime/src/CMakeLists.txt`, export-generation scripts, Doxygen tooling, or developers reading platform guidance.

## Integration Points
It integrates with libomp packaging, exported ABI validation, generated diagnostic includes, or runtime documentation. Changes here can affect downstream shared-library compatibility, generated source files, or user-facing diagnostic text.

## Risks
Text files have weak type checking. Symbol-list edits can accidentally break ABI compatibility. Message-catalog edits can break converter parsing or substitution-field expectations. README support tables may become stale relative to actual CMake/toolchain support.

## Test/Build Signals
Signals are indirect: successful CMake generation, successful `message-converter.py` output for message catalogs, export checks for symbol files, and documentation generation for README-adjacent docs. This research pass did not run those build steps.
