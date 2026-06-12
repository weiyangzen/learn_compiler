# Research: sources/llvm-project/mlir/test/lib/Tools/CMakeLists.txt

## Purpose
Entrypoint for building tool-specific MLIR test libraries under `test/lib/Tools`.

## Important APIs/Data Structures
Uses only `add_subdirectory(PDLL)`.

## Control Flow
CMake descends into the PDLL subdirectory; no local targets are created here.

## Dependencies
Depends on the child `PDLL/CMakeLists.txt` for actual target definitions.

## Integration Points
Connects PDLL test support into the broader MLIR test library build.

## Risks
Adding sibling tool test libraries requires updating this file; currently only PDLL is wired.

## Test/Build Signals
CMake configuration should show the PDLL subdirectory processed.

Source length: 1 lines.
