# Research: sources/llvm-project/third-party/unittest/googlemock/include/gmock/gmock-actions.h

## Purpose
This GoogleMock header defines the action system used by mock expectations: default return values, reusable action handles, once-only actions, polymorphic action adapters, built-in actions, and the `ACTION*` macro family for custom actions.

## Important APIs/data structures
Core types include `DefaultValue<T>`, `DefaultValue<T&>`, `ActionInterface<F>`, `Action<F>`, `OnceAction<F>`, and `PolymorphicAction<Impl>`. Built-in action helpers include `Return`, `ReturnNull`, `ReturnRef`, `ReturnRefOfCopy`, `ByMove`, `ReturnRoundRobin`, `DoDefault`, `SetArgPointee`, `Assign`, `SetErrnoAndReturn`, `Invoke`, `InvokeWithoutArgs`, `IgnoreResult`, `ByRef`, `ReturnNew`, `ReturnArg`, `SaveArg`, `SaveArgPointee`, `SetArgReferee`, `SetArrayArgument`, `DeleteArg`, `ReturnPointee`, and `Throw` when exceptions are enabled. Macros `ACTION` and `ACTION_P` through `ACTION_P10` generate custom action classes.

## Control flow
Actions are converted into typed `Action<R(Args...)>` or `OnceAction<R(Args...)>` objects. At call time, `Action::Perform` applies the stored callable to the argument tuple, while `DoDefault` is represented by an empty function and errors if directly performed. Composite helpers such as `DoAll` and `WithArgs` adapt argument lists and sequence inner actions before producing the final return value.

## Dependencies
The header uses standard functional, memory, string, tuple, type-traits, utility, algorithm, and errno facilities. It depends on GoogleMock internal headers `gmock-internal-utils.h`, `gmock-port.h`, and `gmock-pp.h`.

## Integration points
This is included by `gmock/gmock.h` and is central to `EXPECT_CALL(...).WillOnce(...)` and `WillRepeatedly(...)`. It integrates with matcher/expectation code through typed action conversion and with user code through macros and helper factories.

## Risks
Template conversion rules are complex and produce compile-time failures for incompatible return types, references, move-only values, and argument adapters. Some actions store pointers or references and can dangle if caller lifetimes are wrong. `ByMove` enforces single use at runtime. The `ACTION*` macros generate namespace-scope templates and rely on a maximum of ten explicitly named arguments.

## Test/build signals
Signals include successful compilation of mock expectations using built-in and custom actions, runtime checks for invalid `DoDefault` or repeated `ByMove`, and exception-enabled/disabled coverage for `Throw` and errno actions.
