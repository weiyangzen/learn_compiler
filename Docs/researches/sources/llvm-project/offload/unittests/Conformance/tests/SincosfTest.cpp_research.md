# Research: sources/llvm-project/offload/unittests/Conformance/tests/SincosfTest.cpp

## Purpose
Runs the conformance executable for `sincosf (sin part) and sincosf (cos part)` against host/device math results using the shared offload math-test harness.

## Important APIs/Data Structures
- `FunctionConfig` specializations bind function identity, kernel symbol names, and ULP tolerances.
- Configured names: `sincosf (sin part)`, `sincosf (cos part)`; kernels: `sincosfSinKernel`, `sincosfCosKernel`.
- ULP tolerance values in this file: 4, 4.

## Control Flow
- `main` parses LLVM command-line options with the test description.
- It constructs an `IndexedRange` and uses `ExhaustiveGenerator` for the tested type.
- It reads `cl::getTestConfigs()`, `DEVICE_BINARY_DIR`, and `cl::IsVerbose`, then calls `runTests` for `sincosfSin`, `sincosfCos` through the harness.
- The process exits with `EXIT_SUCCESS` only when all requested harness runs pass.

## Dependencies
- Direct includes are `cstdlib`, `llvm/ADT/StringRef.h`, `math.h`, `mathtest/CommandLineExtras.hpp`, `mathtest/ExhaustiveGenerator.hpp`, `mathtest/IndexedRange.hpp`, `mathtest/TestConfig.hpp`, `mathtest/TestRunner.hpp`. The test depends on the mathtest harness, LLVM command-line/string support, C math declarations, and generated device binaries addressed by `DEVICE_BINARY_DIR`.

## Integration Points
- Integrated by `sources/llvm-project/offload/unittests/Conformance/tests/CMakeLists.txt` through an `add_conformance_test` entry matching this source file.
- Kernel names such as `sincosfSinKernel`, `sincosfCosKernel` must match the generated offload device test binary symbols.
- The Khronos OpenCL C specification comments document the expected tolerance source for the conformance threshold.

## Risks
- The executable relies on harness support for special values, ULP comparison, and target-specific device binary lookup; mismatches can appear as runtime failures rather than compile errors.
- Tolerance values are specification-sensitive, so updates to OpenCL math requirements or device-library behavior may require coordinated changes.
- Exhaustive ranges can be expensive for wide domains, making range bounds and harness slicing important for buildbot runtime.

## Test/Build Signals
- Build signal: the source compiles as an individual conformance executable when its CMake entry is enabled and the mathtest headers are available.
- Runtime signal: `runTests` returns true for all selected configs and the process exits zero.
- Failure signals include command-line parse issues, missing device binary directory contents, unresolved kernel names, or ULP comparisons outside 4, 4.
