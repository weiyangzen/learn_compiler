# Research: sources/llvm-project/openmp/tools/Modules/CMakeLists.txt

## Purpose

install the OpenMP tool CMake helper module files so downstream builds can discover OpenMP target-offload configuration through the OpenMP installation.

## Important APIs and Data Structures

The key API is one `install(FILES "FindOpenMPTarget.cmake" DESTINATION "${OPENMP_INSTALL_LIBDIR}/cmake/openmp" COMPONENT openmp)` command. The source file being packaged is `FindOpenMPTarget.cmake`; the destination is under the OpenMP library install directory's CMake package area.

## Control Flow

At install-generation time, CMake records an install rule for `FindOpenMPTarget.cmake`. During `install`, that module is copied into `${OPENMP_INSTALL_LIBDIR}/cmake/openmp` as part of the `openmp` component, making it available to consumers that add the OpenMP CMake module path.

## Dependencies

CMake commands/functions: `install`. It depends on `OPENMP_INSTALL_LIBDIR` being defined by the parent OpenMP build and on `FindOpenMPTarget.cmake` existing in this directory.

## Integration Points

This integrates with packaging and downstream CMake discovery rather than compilation. The installed module is the detailed finder documented by the adjacent `FindOpenMPTarget.cmake` report.

## Risks

The main risk is install-layout drift: if `OPENMP_INSTALL_LIBDIR` or the expected package directory changes, downstream `find_package` users may not see the module. A missing or renamed module file would break install generation.

## Test and Build Signals

Build/configuration signal is successful generation of the install rule. Packaging signal is that `FindOpenMPTarget.cmake` appears under the installed `cmake/openmp` directory for the `openmp` component.
