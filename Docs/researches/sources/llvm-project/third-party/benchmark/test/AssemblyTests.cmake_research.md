# Research: sources/llvm-project/third-party/benchmark/test/AssemblyTests.cmake

## Purpose
This CMake fragment defines the assembly-level FileCheck test machinery for validating generated code around optimizer barriers such as `DoNotOptimize` and `ClobberMemory`.

## Important APIs/Data Structures
It sets expected compiler versions, builds `ASM_TEST_FLAGS`, and defines the `add_filecheck_test(name)` macro. The macro creates an object library, compiles it to assembly, strips assembly through `tools/strip_asm.py`, and registers FileCheck tests.

## Control Flow
The file warns when the compiler/version is not the expected Clang or GCC baseline, probes flags like `-O3`, `-g0`, and `-fno-stack-protector`, splits flag lists, derives an uppercase compiler ID, and adds FileCheck tests with default `CHECK` prefixes plus compiler-specific prefixes.

## Dependencies
It depends on CMake's compiler ID/version variables, `CheckCXXCompilerFlag`, the `split_list` module, `benchmark::benchmark`, `LLVM_FILECHECK_EXE`, and the repository's `tools/strip_asm.py`.

## Integration Points
`test/CMakeLists.txt` includes this file when `BENCHMARK_ENABLE_ASSEMBLY_TESTS` is enabled and registers assembly tests such as `donotoptimize_assembly_test` and `clobber_memory_assembly_test`.

## Risks
Assembly checks are sensitive to compiler version, target architecture, optimization flags, and assembly stripping. The file warns but still attempts to run under unsupported compilers.

## Test/Build Signals
Successful build creates `copy_<test>` targets and CTest entries named `run_<test>_<prefix>`. Missing FileCheck is treated as fatal by the parent CMake logic.
