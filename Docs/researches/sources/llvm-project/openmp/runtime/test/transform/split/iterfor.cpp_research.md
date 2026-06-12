# Research: sources/llvm-project/openmp/runtime/test/transform/split/iterfor.cpp

## Purpose
This C++ runtime test belongs to the OpenMP loop transformation directive lowering as exercised through libomp tests area. It validates `#pragma omp split`, including fixed-count and `omp_fill` segment distribution over custom iterator C++ loops.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `omp_fill`. OpenMP clauses/directive keywords exercised: `split`. C++/C aggregate types/classes: `Reporter`, `Iterator`.

## Control Flow
Entry/helper functions observed: `print`, `main`. The test prints a deterministic marker stream before, during, and after the transformed loop nest; `FileCheck --match-full-lines` verifies the exact traversal and object-lifetime sequence. Key OpenMP directives encountered: `#pragma omp split counts(1, omp_fill, 1)`.

## Dependencies
Includes: `#include <cstdlib>`, `#include <cstdarg>`, `#include <cstdio>`.

## Integration Points
Integrates with Clang/libomp lit substitutions through `%libomp-cxx20-compile-and-run | FileCheck %s --match-full-lines`. It is a runtime-facing regression for front-end loop transformation lowering rather than a standalone library component.

## Risks
The expected output is order-sensitive; scheduler or diagnostic noise can cause FileCheck failures even if the computation is otherwise correct. The test also relies on compiler support for newer OpenMP transformation directives; unsupported compilers should be gated by lit constraints.

## Test/Build Signals
Build/run lines: `%libomp-cxx20-compile-and-run | FileCheck %s --match-full-lines`. Constraints: No explicit `REQUIRES`, `UNSUPPORTED`, or `XFAIL` constraints are declared. FileCheck expectations are present; sample signals: `CHECK: do`, `CHECK: [range] ctor`, `CHECK: v=0`, `CHECK: v=1`, `CHECK: v=2`, plus 3 more. Runtime status/output literals include `done\n`.
