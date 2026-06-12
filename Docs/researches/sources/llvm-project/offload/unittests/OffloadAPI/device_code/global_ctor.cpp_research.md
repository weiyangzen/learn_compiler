# Research: sources/llvm-project/offload/unittests/OffloadAPI/device_code/global_ctor.cpp

## Purpose
Supplies the `global_ctor` device-code artifact used by OffloadAPI tests to validate kernel launch, symbol lookup, memory, or global-variable behavior.

## Important APIs/Data Structures
- Extern C kernels/functions parsed from this file: none.
- Extern C globals parsed from this file: none.
- Attributes used: none.

## Control Flow
- The source is compiled into a device binary, then loaded by host tests with `TestEnvironment::loadDeviceBinary`.
- Host tests create an OffloadAPI program from the binary, resolve the relevant symbol, launch it, and validate side effects through memory copies or symbol reads.
- Constructor-marked globals/functions initialize device state before the host test reads or launches dependent symbols.

## Dependencies
- This file intentionally has minimal includes and depends primarily on the offload device compiler's built-in kernel/global semantics.
- The matching host tests are in the kernel and memory suites, especially `olLaunchKernel.cpp` and `olMemcpy.cpp` for named binaries.

## Integration Points
- Registered by the device-code CMake list under the binary name `global_ctor`.
- The exported symbol names must remain stable because host tests look them up by string.

## Risks
- Changing parameter order, symbol names, or memory side effects breaks host tests without any source-level coupling.
- Backend differences in local memory, global constructors/destructors, or indexing builtins may surface as target-specific failures.

## Test/Build Signals
- Build signal: the device compiler produces backend-specific binary artifacts for this file.
- Runtime signal: host gtests can load the artifact, resolve expected symbols, launch kernels, and observe expected memory/global results.
