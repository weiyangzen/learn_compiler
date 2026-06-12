# Research: sources/llvm-project/third-party/boost-math/CMakeLists.txt

## Purpose
This CMake file exposes Boost.Math as a header-only `INTERFACE` library named `boost_math`, with an alias target `Boost::math`. It supports standalone use and integration inside a larger Boost superproject.

## Important APIs/Data Structures
The central target is `boost_math`. Public include paths are supplied through `target_include_directories(boost_math INTERFACE include)`. For CMake 3.19 and newer, recursive header globbing attaches headers as private target sources for IDE/source visibility.

## Control Flow
CMake declares project version `1.89.0`, creates the interface target, then computes `BOOST_MATH_STANDALONE` via `cmake_dependent_option`. In standalone mode, it publishes `BOOST_MATH_STANDALONE=1`; otherwise it links interface dependencies against Boost component targets such as `Boost::config`, `Boost::random`, and `Boost::throw_exception`. Test handling first respects `BUILD_TESTING` when a local test CMake file exists, and otherwise enables CTest/install rules only when this directory is the root project.

## Dependencies
It requires CMake `3.5...3.16` compatibility syntax and optional `CMakeDependentOption`, `CTest`, and `GNUInstallDirs`. Non-standalone builds require several Boost CMake targets from the parent project.

## Integration Points
Consumers link `Boost::math` or `boost_math`. The file also integrates with a root-project test/install workflow and with Boost superproject builds by toggling standalone mode when `BOOST_SUPERPROJECT_VERSION` is present.

## Risks
Header globbing is version-dependent and can miss source-list changes on older CMake. Non-standalone builds assume imported Boost component targets exist. Test addition depends on a `test/CMakeLists.txt` not covered by this work item.

## Test/Build Signals
Useful signals are CMake configure success, the status message reporting standalone mode, target creation for `Boost::math`, and successful `add_subdirectory(test)` or install generation when applicable.
