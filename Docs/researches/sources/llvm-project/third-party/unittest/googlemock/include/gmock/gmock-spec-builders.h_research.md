# Research: sources/llvm-project/third-party/unittest/googlemock/include/gmock/gmock-spec-builders.h

## Purpose
This is the core expectation-specification header for GoogleMock. It implements the public `ON_CALL` and `EXPECT_CALL` syntax, expectation handles, ordering primitives, mock verification APIs, and the typed `FunctionMocker` dispatch path used by generated mock methods.

## Important APIs/Data Structures
`testing::Mock` provides static utilities for leak allowance, verification, clearing, and querying strictness. `Expectation`, `ExpectationSet`, `Sequence`, and `InSequence` model expectation handles and ordering dependencies.

`internal::OnCallSpec<F>` stores default action matchers, an optional tuple-level matcher, and an `Action<F>`. `internal::ExpectationBase` stores source location, cardinality, prerequisites, call count, retirement state, actions, and syntax-clause state. `internal::TypedExpectation<R(Args...)>` adds argument matchers, repeated action state, matching logic, and action selection. `internal::FunctionMocker<R(Args...)>` owns default specs and expectations and performs invocation matching.

`MockSpec<F>` is the fluent builder returned by generated `gmock_Method` overloads. `MockFunction<F>` exposes a single mockable `Call` method and can produce a `std::function` proxy.

## Control Flow
`ON_CALL` and `EXPECT_CALL` expand through `GMOCK_ON_CALL_IMPL_`, which calls a generated `gmock_` setter and then either `InternalDefaultActionSetAt` or `InternalExpectedAt`. Specs enforce legal clause ordering as methods are chained.

At invocation, generated mock methods call `SetOwnerAndName` then `FunctionMocker::Invoke`. If there are no expectations, it applies the matching default action and reports according to the mock's call reaction. Otherwise it finds the newest matching active expectation under `g_gmock_mutex`, increments call counts, retires prerequisites as needed, obtains the next action, releases the lock, performs the action, and finally reports success, unexpected calls, or excessive calls.

## Dependencies
It depends on actions, cardinalities, matchers, internal utilities, the gMock port layer, and `gtest/gtest.h`. It uses mutex annotations and `ThreadLocal` from GoogleTest internals.

## Integration Points
Generated mock method macros from `gmock-function-mocker.h` build on `FunctionMocker` and `MockSpec`. Runtime definitions live in `gmock-spec-builders.cc`. Strictness wrappers call private `Mock` registration APIs declared here.

## Risks
The header mixes public DSL, internal state machines, and concurrency-sensitive invocation code. Risks include clause-order regressions, default action lifetime problems, deadlocks if action execution occurs under the global mutex, and logic races from interleaving expectation setup with mock calls, which the comments declare undefined behavior.

## Test/Build Signals
Strong signals include spec-builder tests for clause ordering, overload handling with omitted matcher lists, expectation ordering, action cardinality warnings, default action fallback, concurrent invocation, leak verification, and `MockFunction` callback usage. Template compile time and diagnostics are also important because much of this header is instantiated per mock signature.
