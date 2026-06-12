# Research: sources/llvm-project/offload/unittests/OffloadAPI/common/Environment.hpp

## Purpose
Declares the shared OffloadAPI test environment interface for discovering devices, retrieving the host device, and loading backend-specific device binaries.

## Important APIs/Data Structures
- `TestEnvironment::Device` stores an `ol_device_handle_t` plus a printable test name.
- Exposes `getDevices`, `getHostDevice`, and `loadDeviceBinary`.
- Uses `llvm::MemoryBuffer` for binary ownership and OffloadAPI handle types for platform/device integration.

## Control Flow
- This header has no runtime control flow; it defines the contract consumed by fixtures and tests.
- Callers obtain a cached device list, use the host device for host-only tests, or request a named binary for a selected device.

## Dependencies
- Includes `llvm/Support/MemoryBuffer.h`, `OffloadAPI.h`, `gtest/gtest.h`; depends on OffloadAPI, gtest, and LLVM memory-buffer support.

## Integration Points
- Included by `Fixtures.hpp` and implemented by `Environment.cpp`.
- Parameterized gtests use `getDevices()` to instantiate one run per non-host device.

## Risks
- The contract assumes stable OffloadAPI handles after initialization; callers rely on the wrapper lifetime in `Environment.cpp`.
- Binary loading is backend-dependent and requires the implementation to keep extension mapping current.

## Test/Build Signals
- Build signal: all OffloadAPI tests including this header compile with the common include path.
- Runtime signal: fixtures can retrieve at least a host device and optionally one or more accelerator devices.
