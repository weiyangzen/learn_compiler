# Research: sources/llvm-project/openmp/cmake/modules/LibompCheckFortranFlag.cmake

## Purpose
This module provides a helper for checking whether a Fortran compiler accepts the current flag environment for libomp-related Fortran module builds.

## Important APIs/Data Structures
The function `libomp_check_fortran_flag(flag boolean)` writes a minimal Fortran "Hello World" program into a CMake compile check and stores the result in the variable named by `boolean`.

## Control Flow
If the result variable is not already defined, the function creates a trivial Fortran source string, sets failure regexes for error/unknown/skipping output, includes `CheckFortranSourceCompiles`, runs `check_fortran_source_compiles`, and propagates the result to the caller.

## Dependencies
It depends on CMake Fortran language support and the `CheckFortranSourceCompiles` module. The `flag` parameter is part of the interface but the body relies on the ambient CMake required flags rather than directly using it.

## Integration Points
Used by libomp CMake logic when deciding whether Fortran module generation or Fortran-specific flags are viable.

## Risks
The unused `flag` parameter can be misleading. Results depend on the current `CMAKE_REQUIRED_FLAGS` and Fortran compiler configuration at call time.

## Test/Build Signals
The boolean output controls later configuration decisions. A failed probe should disable the corresponding Fortran flag or feature path.
