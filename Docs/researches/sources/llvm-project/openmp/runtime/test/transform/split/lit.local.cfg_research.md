# Research: sources/llvm-project/openmp/runtime/test/transform/split/lit.local.cfg

## Purpose
This lit configuration belongs to the OpenMP loop transformation directive lowering as exercised through libomp tests area. It validates `#pragma omp split`, including fixed-count and `omp_fill` segment distribution over canonical integer loops.

## Important APIs/Data Structures
The file primarily uses literals, loop variables, and lit configuration rather than exported APIs or named data structures.

## Control Flow
No C/C++ function body is declared; control is through configuration or macro expansion. The test prints a deterministic marker stream before, during, and after the transformed loop nest; `FileCheck --match-full-lines` verifies the exact traversal and object-lifetime sequence.

## Dependencies
The file depends on lit configuration variables already available to the OpenMP runtime test suite.

## Integration Points
Integrates with Clang/libomp lit substitutions through No lit `RUN:` line is present; this file is likely consumed by another listed test or local lit configuration. It is a runtime-facing regression for front-end loop transformation lowering rather than a standalone library component.

## Risks
The test also relies on compiler support for newer OpenMP transformation directives; unsupported compilers should be gated by lit constraints. Configuration mistakes can silently affect every split-transform test in the directory rather than a single source file.

## Test/Build Signals
Build/run lines: No lit `RUN:` line is present; this file is likely consumed by another listed test or local lit configuration. Constraints: No explicit `REQUIRES`, `UNSUPPORTED`, or `XFAIL` constraints are declared. As an include/configuration file, its signal is indirect through tests that include or load it.
