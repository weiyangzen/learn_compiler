# Research: sources/llvm-project/orc-rt/include/CMakeLists.txt

## Purpose
Defines the ORC-RT public header interface target and install rules.

## Important APIs/Data Structures
Lists `ORC_RT_HEADERS`, `ORC_RT_GENERATED_HEADERS`, creates `orc-rt-headers` as an interface library, sets build/install include directories, assigns `PUBLIC_HEADER`, and installs the generated config header.

## Control Flow
CMake records static and generated headers, creates an interface-only target, exposes source and binary include directories, and installs headers under `${CMAKE_INSTALL_INCLUDEDIR}`.

## Dependencies
Depends on `PROJECT_SOURCE_DIR`, `PROJECT_BINARY_DIR`, `CMAKE_INSTALL_INCLUDEDIR`, and generated `orc-rt-c/config.h`.

## Integration Points
Consumers link or depend on `orc-rt-headers` to receive public include paths. Install rules package headers for ORC-RT development use.

## Risks
The header list contains `orc-rt-c/CoreTyspe.h`, which appears to be a typo for `CoreTypes.h`; that can break public-header install/package workflows. The list also includes headers outside this work item, so changes there affect this target.

## Test/Build Signals
Build-tree inclusion should work through include directories. Install or packaging steps are the likely place to catch the `CoreTyspe.h` spelling issue.
