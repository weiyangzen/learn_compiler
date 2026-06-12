# Research: sources/llvm-project/openmp/tools/archer/tests/lit.cfg

## Purpose

define the lit configuration and substitutions for libarcher tests.

## Important APIs and Data Structures

lit `ShTest`, dynamic-library path helpers, compiler/linker flag substitutions, TSan feature detection, `ARCHER_OPTIONS`, `%libarcher-*` compile/run substitutions, and FileCheck path wiring. Declared functions/classes/tests include `get_path_separator`, `append_dynamic_library_path`, `append_path`.

## Control Flow

The config sets suite roots, adjusts environment paths, constructs compile flags with OpenMP and Archer/TSan options, adds available features, and maps RUN-line substitutions to compiler and execution commands.

## Dependencies

No external include/import dependency is declared directly in this file.

## Integration Points

Consumed by lit for all `tools/archer/tests` RUN lines and configured by the adjacent CMake test setup.

## Risks

Incorrect substitutions or environment paths can make every Archer test fail independent of source behavior. TSan suppression flags also affect whether tests report expected races.

## Test and Build Signals

Build signal is successful compilation of this source in its parent test/build context. The surrounding Archer suite generally depends on TSan-capable builds.
