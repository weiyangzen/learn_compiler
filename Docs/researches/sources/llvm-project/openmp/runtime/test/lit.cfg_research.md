# Research: sources/llvm-project/openmp/runtime/test/lit.cfg

## Purpose
Configures the libomp runtime lit test suite, including substitutions, compiler flags, environment normalization, feature detection, and platform-specific test availability.

## Important APIs/Data Structures
- Includes/declarations: no external include directives are present in this file.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `omp_header_directory`, `omp_taskgraph_experimental`.
- OpenMP directives used: none.
- Local helpers, macros, or test entry points: the file is primarily declarative or lit configuration.
- Lit substitutions configured in this file include `"%libomp-compile-and-run", \
    "%libomp-compile && %libomp-run"`, `"%libomp-irbuilder-compile-and-run", \
    "%libomp-irbuilder-compile && %libomp-run"`, `"%libomp-c99-compile-and-run", \
    "%libomp-c99-compile && %libomp-run"`, `"%libomp-cxx-compile-and-run", \
    "%libomp-cxx-compile && %libomp-run"`, `"%libomp-cxx20-compile-and-run", \
    "%libomp-cxx20-compile && %libomp-run"`, `"%libomp-cxx-compile-c", \
    "%clangXX %openmp_flags %flags -std=c++17 -x c++ %s -o %t" + libs`, `"%libomp-cxx-compile", \
    "%clangXX %openmp_flags %flags -std=c++17 %s -o %t" + libs`, `"%libomp-cxx20-compile", \
    "%clangXX %openmp_flags %flags -std=c++20 %s -o %t" + libs`, `"%libomp-compile", \
    "%clang %openmp_flags %flags %s -o %t" + libs`, `"%libomp-irbuilder-compile", \
    "%clang %openmp_flags %flags -fopenmp-enable-irbuilder %s -o %t" + libs`, `"%libomp-c99-compile", \
    "%clang %openmp_flags %flags -std=c99 %s -o %t" + libs`, `"%libomp-run", "%t"`, `"%clangXX", config.test_cxx_compiler`, `"%clang", config.test_c_compiler`, `"%openmp_flags", config.test_openmp_flags`, `"%flags", config.test_flags` along with feature and environment setup.

## Control Flow
This file is included or loaded by other tests; its control flow is exposed through helper functions, declarations, or configuration callbacks rather than a standalone `main`. Observable behavior is also part of the control flow: printed trace lines are matched by FileCheck patterns embedded in the source comments.

## Dependencies
Important environment/configuration symbols referenced include `PYLINT_IMPORT`, `PATH`, `DYLD_LIBRARY_PATH`, `LIBRARY_PATH`, `VE_LD_LIBRARY_PATH`, `LD_LIBRARY_PATH`, `F90`, `REQUIRES`, `UNSUPPORTED`, `XFAIL`, `SDK`, `PIPE`, `OMPT`, `AIX`, `OBJECT_MODE`, `LIT`, `CPU`, `MSVC`, `INTEL_LICENSE_FILE`, `CHECK_OPENMP_ENV`, `DYLD_INSERT_LIBRARIES`, `LD_PRELOAD`.

## Integration Points
The file has no direct `RUN:` line and is integrated by inclusion or import from other tests. It includes the shared OMPT callback tool helper so callback traces are produced uniformly. As the test-suite configuration file, it is consumed by lit before individual tests run and defines substitutions used by the rest of the suite.

## Risks
- Affinity/topology behavior depends on host CPU masks, place availability, and optional hwloc support.
- OMPT and FileCheck-heavy tests are sensitive to callback ordering, return-address formatting, and platform feature gates.
- Concurrency regressions may appear as rare hangs, lost updates, or nondeterministic traces rather than simple compile failures.

## Test/Build Signals
- No standalone lit build/run signal is present; validation occurs through files that include or import this helper.
