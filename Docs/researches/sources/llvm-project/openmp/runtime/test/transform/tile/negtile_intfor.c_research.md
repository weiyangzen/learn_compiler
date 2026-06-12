# Research: sources/llvm-project/openmp/runtime/test/transform/tile/negtile_intfor.c

## Purpose
This C runtime test belongs to the OpenMP loop transformation directive lowering as exercised through libomp tests area. It validates `#pragma omp tile`, including tile-size handling over integer and range-based loops over canonical integer loops.

## Important APIs/Data Structures
OpenMP clauses/directive keywords exercised: `tile`. Important macros: `#define HEADER`.

## Control Flow
Entry/helper functions observed: `main`. The test prints a deterministic marker stream before, during, and after the transformed loop nest; `FileCheck --match-full-lines` verifies the exact traversal and object-lifetime sequence. Key OpenMP directives encountered: `#pragma omp tile sizes(tilesize, tilesize)`.

## Dependencies
Includes: `#include <stdlib.h>`, `#include <stdio.h>`. Macros/configuration in the file include `#define HEADER`.

## Integration Points
Integrates with Clang/libomp lit substitutions through `%libomp-compile-and-run | FileCheck %s --match-full-lines`. It is a runtime-facing regression for front-end loop transformation lowering rather than a standalone library component.

## Risks
The expected output is order-sensitive; scheduler or diagnostic noise can cause FileCheck failures even if the computation is otherwise correct. The test also relies on compiler support for newer OpenMP transformation directives; unsupported compilers should be gated by lit constraints.

## Test/Build Signals
Build/run lines: `%libomp-compile-and-run | FileCheck %s --match-full-lines`. Constraints: No explicit `REQUIRES`, `UNSUPPORTED`, or `XFAIL` constraints are declared. FileCheck expectations are present; sample signals: `CHECK:      do`, `CHECK-NEXT: i=7 j=7`, `CHECK-NEXT: i=7 j=10`, `CHECK-NEXT: i=7 j=13`, `CHECK-NEXT: i=7 j=16`, plus 17 more. Runtime status/output literals include `done\n`.
