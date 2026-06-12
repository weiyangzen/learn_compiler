# Research: sources/llvm-project/third-party/benchmark/test/donotoptimize_assembly_test.cc

## Purpose
This assembly test verifies `benchmark::DoNotOptimize()` code-generation behavior for rvalues, lvalues, const values, pointers, arrays, large objects, and non-trivially-copyable objects.

## Important APIs/Data Structures
The file defines C-linkage extern variables, `NotTriviallyCopyable`, `Large`, `ExtraLarge`, helper `Add42`, and many `test_*` functions annotated with FileCheck expectations.

## Control Flow
Each test function applies `DoNotOptimize` to a specific value category/type and FileCheck asserts the generated assembly preserves required loads, stores, divisions, increments, or pointer materialization.

## Dependencies
It depends on public benchmark headers, compiler-specific assembly output, and `AssemblyTests.cmake` FileCheck registration.

## Integration Points
`DoNotOptimize()` is the primary API for preventing the compiler from removing measured computations, so this file guards a core correctness contract.

## Risks
Assembly expectations are fragile across compilers, versions, optimization levels, ABIs, and target architectures. Some checks have GNU/Clang-specific prefixes.

## Test/Build Signals
When assembly tests are enabled, CMake registers this with `add_filecheck_test(donotoptimize_assembly_test)`.
