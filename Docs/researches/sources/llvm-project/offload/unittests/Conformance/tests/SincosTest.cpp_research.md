# Research: sources/llvm-project/offload/unittests/Conformance/tests/SincosTest.cpp

## Purpose
Runs the conformance executable for `sincos` by testing its separately exposed sine and cosine result paths against the shared offload math-test harness.

## Important APIs/Data Structures
- `FunctionConfig` specializations bind function identity, kernel symbol names, and ULP tolerances.
- Configured names: `sincos (sin part)`, `sincos (cos part)`; kernels: `sincosSinKernel`, `sincosCosKernel`.
- ULP tolerance values in this file: 4, 4.
- `sincosSin` and `sincosCos` adapt the two-output C API into unary functions accepted by `runTests`.

## Control Flow
- `main` parses LLVM command-line options with the test description.
- It constructs an `IndexedRange` and uses `RandomGenerator` for the tested type.
- Randomized coverage uses `Seed = 42` and `Size = 1ULL << 32` over the configured range.
- It runs `runTests<sincosSin>` and `runTests<sincosCos>` against the same generator and requires both parts to pass.
- The process exits with `EXIT_SUCCESS` only when all requested harness runs pass.

## Dependencies
- Direct includes are `cstdlib`, `llvm/ADT/StringRef.h`, `math.h`, `mathtest/CommandLineExtras.hpp`, `mathtest/IndexedRange.hpp`, `mathtest/RandomGenerator.hpp`, `mathtest/RandomState.hpp`, `mathtest/TestConfig.hpp`, `mathtest/TestRunner.hpp`. The test depends on the mathtest harness, LLVM command-line/string support, C math declarations, and generated device binaries addressed by `DEVICE_BINARY_DIR`.

## Integration Points
- Integrated by `sources/llvm-project/offload/unittests/Conformance/tests/CMakeLists.txt` through an `add_conformance_test` entry matching this source file.
- Kernel names such as `sincosSinKernel`, `sincosCosKernel` must match the generated offload device test binary symbols.
- The Khronos OpenCL C specification comments document the expected tolerance source for the conformance threshold.

## Risks
- The executable relies on harness support for special values, ULP comparison, and target-specific device binary lookup; mismatches can appear as runtime failures rather than compile errors.
- Tolerance values are specification-sensitive, so updates to OpenCL math requirements or device-library behavior may require coordinated changes.
- Random tests are deterministic but very large in nominal size, so practical coverage depends on harness configuration and selected test configs.
- Because the C API writes through two pointers, the adapters only validate one returned component at a time and assume the companion output call path is side-effect-free.

## Test/Build Signals
- Build signal: the source compiles as an individual conformance executable when its CMake entry is enabled and the mathtest headers are available.
- Runtime signal: `runTests` returns true for all selected configs and the process exits zero.
- Failure signals include command-line parse issues, missing device binary directory contents, unresolved kernel names, or ULP comparisons outside 4, 4.
