# Research: sources/llvm-project/third-party/unittest/googlemock/src/gmock-spec-builders.cc

## Purpose
This file implements the runtime machinery behind `ON_CALL`, `EXPECT_CALL`, expectation ordering, mock verification, mock leak detection, uninteresting-call reactions, and the global mock registry.

## Important APIs/Data Structures
It defines `internal::g_gmock_mutex`, `internal::g_gmock_implicit_sequence`, `LogWithLocation`, `ReportUninterestingCall`, and the non-template methods of `ExpectationBase` and `UntypedFunctionMockerBase`.

The anonymous `MockObjectState` records first-use source location, test name, leak allowance, and registered function mockers. `MockObjectRegistry` maps mock object addresses to those states and reports leaked mocks at process exit. `UninterestingCallReactionMap` maps mock object addresses to `kAllow`, `kWarn`, or `kFail`.

## Control Flow
Expectation setup records source locations and registers mockers in the global registry. Invocation matching is coordinated through `g_gmock_mutex` in template code from the header, while this file supplies prerequisite traversal, action-count checking, call-count descriptions, and verification clearing.

`Mock::VerifyAndClearExpectations` and `VerifyAndClear` lock the global mutex, iterate all registered function mockers for an object, and clear expectations/default actions. Destruction of the global registry reports leaked non-allowed mocks and exits with failure because normal GoogleTest reporting is no longer available.

## Dependencies
It includes `gmock/gmock-spec-builders.h`, `gmock/gmock.h`, `gtest/gtest.h`, and `gtest/internal/gtest-port.h`, plus standard containers and streams. Platform-specific includes support `_exit` and QURT fatal handling.

## Integration Points
The templates in `gmock-spec-builders.h` rely on these definitions for global synchronization and registry behavior. `gmock-nice-strict.h` calls `Mock` reaction APIs implemented here. `gmock.cc` supplies the flags read by leak detection and call-reaction defaults.

## Risks
This is concurrency- and lifetime-sensitive code. It intentionally unlocks around deletion of expectations and default actions to avoid deadlocks when actions own mocks. Leak reporting runs during static destruction and calls `_exit(1)`, which can surprise embedding environments. Interleaving mock calls with expectation setup remains undefined behavior.

## Test/Build Signals
High-value tests cover verification failures, over-saturation, prerequisite ordering, `InSequence`, default action clearing, reaction modes, leak detection and `AllowLeak`, registry cleanup on mock destruction, and concurrent mock invocations that should not corrupt expectation state.
