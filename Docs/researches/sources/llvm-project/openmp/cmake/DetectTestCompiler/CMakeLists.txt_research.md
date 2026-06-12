# Research: sources/llvm-project/openmp/cmake/DetectTestCompiler/CMakeLists.txt

## Purpose
This nested CMake project probes the compilers used for OpenMP testing and writes compact compiler information files consumed by the main OpenMP test configuration.

## Important APIs/Data Structures
The central function is `write_compiler_information(lang)`, which writes `CCompilerInformation.txt` or `CXXCompilerInformation.txt`. Each file stores compiler path, compiler ID, version, OpenMP/thread flags, ThreadSanitizer support, frame-pointer flag support, and `omp.h` availability.

## Control Flow
The project enables C and C++. It finds OpenMP or falls back to `-fopenmp`, finds pthread-capable threads, checks `-fno-omit-frame-pointer`, checks `-fsanitize=thread`, checks for `omp.h` in C and C++, then writes both information files.

## Dependencies
It uses CMake modules `CheckCCompilerFlag`, `CheckCXXCompilerFlag`, `CheckIncludeFile`, `CheckIncludeFileCXX`, `FindOpenMP`, and `FindThreads`.

## Integration Points
The output files are parsed by `OpenMPTesting.cmake` through `extract_test_compiler_information` and `set_test_compiler_information`.

## Risks
The information format is positional and escaped with semicolons, so consumers are sensitive to field ordering. Fallback `-fopenmp` may not be valid for all compilers.

## Test/Build Signals
Configuration success produces the two compiler information files. Their contents determine whether OpenMP check targets are enabled and how lit invokes test compilers.
