# Research: sources/llvm-project/openmp/runtime/src/exports_so.txt

## Purpose
This text file lists exported shared-library symbols for the normal libomp runtime ABI.

## Important APIs/Data Structures
- OpenMP C entry points (`omp_*`, `omp_get_*`, `omp_set_*`).
- Fortran and GNU compatibility entry points (`GOMP_*`, `omp_*_`).
- Internal runtime entry points expected to remain exported for ABI compatibility.

## Control Flow
Build/export tooling consumes this symbol list to constrain or validate the shared object export surface.

## Dependencies
The file is consumed by the runtime build/documentation tooling rather than compiled directly. Its meaning depends on CMake rules in `runtime/src/CMakeLists.txt`, export-generation scripts, Doxygen tooling, or developers reading platform guidance.

## Integration Points
It integrates with libomp packaging, exported ABI validation, generated diagnostic includes, or runtime documentation. Changes here can affect downstream shared-library compatibility, generated source files, or user-facing diagnostic text.

## Risks
Text files have weak type checking. Symbol-list edits can accidentally break ABI compatibility. Message-catalog edits can break converter parsing or substitution-field expectations. README support tables may become stale relative to actual CMake/toolchain support.

## Test/Build Signals
Signals are indirect: successful CMake generation, successful `message-converter.py` output for message catalogs, export checks for symbol files, and documentation generation for README-adjacent docs. This research pass did not run those build steps.
