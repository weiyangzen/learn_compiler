# Research: sources/llvm-project/openmp/runtime/src/exports_test_so.txt

## Purpose
This text file lists additional symbols exported for test-oriented libomp builds.

## Important APIs/Data Structures
- Test-visible `__kmp*` and runtime helper symbols.
- A narrower export surface than the main shared-library export list.

## Control Flow
Test builds use this list when validating or generating an export table that exposes internals needed by tests.

## Dependencies
The file is consumed by the runtime build/documentation tooling rather than compiled directly. Its meaning depends on CMake rules in `runtime/src/CMakeLists.txt`, export-generation scripts, Doxygen tooling, or developers reading platform guidance.

## Integration Points
It integrates with libomp packaging, exported ABI validation, generated diagnostic includes, or runtime documentation. Changes here can affect downstream shared-library compatibility, generated source files, or user-facing diagnostic text.

## Risks
Text files have weak type checking. Symbol-list edits can accidentally break ABI compatibility. Message-catalog edits can break converter parsing or substitution-field expectations. README support tables may become stale relative to actual CMake/toolchain support.

## Test/Build Signals
Signals are indirect: successful CMake generation, successful `message-converter.py` output for message catalogs, export checks for symbol files, and documentation generation for README-adjacent docs. This research pass did not run those build steps.
