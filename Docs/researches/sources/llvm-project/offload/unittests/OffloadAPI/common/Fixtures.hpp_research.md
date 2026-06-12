# Research: sources/llvm-project/offload/unittests/OffloadAPI/common/Fixtures.hpp

## Purpose
Provides shared gtest assertion macros, helpers, and fixtures for OffloadAPI unit tests.

## Important APIs/Data Structures
- Assertion macros include `ASSERT_SUCCESS`, `ASSERT_SUCCESS_OR_UNSUPPORTED`, `ASSERT_ERROR`, `ASSERT_ANY_ERROR`, `RETURN_ON_FATAL_FAILURE`, `OFFLOAD_TESTS_INSTANTIATE_DEVICE_FIXTURE`, wrapping `ol_result_t` success, unsupported, and expected-error checks.
- Fixture/data structures include `ManuallyTriggeredTask`, `OffloadTest`, `OffloadDeviceTest`, `OffloadPlatformTest`, `OffloadProgramTest`, `OffloadKernelTest`, `OffloadGlobalTest`, `OffloadQueueTest`, `OffloadEventTest`, `LaunchKernelTestBase`, `LaunchSingleKernelTestBase`.
- `ManuallyTriggeredTask` enqueues a host callback and creates a completion event so tests can control queue progress.
- `threadify` runs a body across 20 threads with scoped gtest tracing.

## Control Flow
- Base fixtures layer from `OffloadTest` through device, platform, program, kernel, global, and queue fixtures.
- SetUp methods retrieve handles or create resources; TearDown methods destroy programs, queues, or events when present.
- `RETURN_ON_FATAL_FAILURE` stops setup/teardown chains after fatal gtest failures or skips.

## Dependencies
- Includes `OffloadAPI.h`, `OffloadPrint.hpp`, `gtest/gtest.h`, `thread`, `Environment.hpp`.
- Depends on OffloadAPI handles and common environment APIs for device discovery and binary loading.

## Integration Points
- Included by API-specific test sources to avoid repeated setup boilerplate.
- The fixtures connect host-side tests to device binaries through `OffloadProgramTest::SetUpWith` and symbol lookup through kernel/global fixtures.

## Risks
- Resource lifetime errors in these fixtures affect many suites at once.
- The assertion macros treat a null `ol_result_t` as success; tests must use the right macro for expected failures.
- Threaded helper coverage can expose runtime races but may also make failures harder to localize.

## Test/Build Signals
- Build signal: all fixture users compile with common include paths and gtest available.
- Runtime signal: fixture setup produces valid device, program, queue, kernel, and global handles or skips cleanly when no device is available.
