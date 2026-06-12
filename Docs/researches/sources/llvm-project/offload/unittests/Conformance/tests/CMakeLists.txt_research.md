# Research: sources/llvm-project/offload/unittests/Conformance/tests/CMakeLists.txt

## Purpose
Registers the individual math conformance executables in this directory, mapping public math function names to their C++ test source files.

## Important APIs/Data Structures
- Primary build API is `add_conformance_test`.
- The file declares 69 registrations, including `acos`, `acosf`, `acosf16`, `acoshf`, `acoshf16`, `acospif16`, `asin`, `asinf`, `asinf16`, `asinhf`, `asinhf16`, `atanf` and the remaining tests through `tanpif16`.
- Each registration pairs a test target name with a `*Test.cpp` file that supplies `FunctionConfig`, generator setup, and `runTests` execution.

## Control Flow
- CMake evaluates this file linearly and emits one conformance test target per registration.
- No local conditionals are present, so enablement is controlled by parent CMake logic and availability of the helper macro.
- The registration list is the bridge from source files to runnable conformance binaries.

## Dependencies
- Depends on the parent scope defining `add_conformance_test` and on every listed source file being present: `AcosTest.cpp`, `AcosfTest.cpp`, `Acosf16Test.cpp`, `AcoshfTest.cpp`, `Acoshf16Test.cpp`, `Acospif16Test.cpp`, `AsinTest.cpp`, `AsinfTest.cpp`, `Asinf16Test.cpp`, `AsinhfTest.cpp`, ... .

## Integration Points
- Parent conformance CMake code consumes these entries to compile tests with the mathtest harness and generated device binaries.
- Adding, renaming, or deleting a `*Test.cpp` file requires this list to stay synchronized.

## Risks
- A missing registration silently leaves a source file unbuilt, while a stale registration fails configuration or build.
- The list includes many similarly named float, double, f16, and pi-scaled functions, so typo risk is high around suffixes.

## Test/Build Signals
- Build signal: CMake configuration succeeds and emits all expected conformance test targets.
- Runtime signal: the registered executables run through the test harness and report zero exit status.
