# Research: sources/llvm-project/third-party/unittest/googlemock/include/gmock/gmock-nice-strict.h

## Purpose
This header implements `NiceMock`, `NaggyMock`, and `StrictMock`, the wrappers that change how a mock object reacts to uninteresting calls. They respectively allow, warn about, or fail such calls.

## Important APIs/Data Structures
Public templates `testing::NiceMock<MockClass>`, `NaggyMock<MockClass>`, and `StrictMock<MockClass>` privately inherit from an internal registration helper and publicly inherit from `MockClass`.

`internal::NiceMockImpl`, `NaggyMockImpl`, and `StrictMockImpl` register the object address with `testing::Mock` in their constructors and unregister the call reaction in destructors. `internal::HasStrictnessModifier<T>()` uses overload probing to reject nested strictness wrappers.

## Control Flow
Construction order is deliberate: the internal helper base is constructed before `MockClass`, so the mock's constructor runs under the configured call reaction. Destruction happens in the opposite order, so `MockClass` is destroyed while the same reaction is still registered. Each wrapper forwards zero, one, or many constructor arguments to `MockClass`, and static assertions enforce that the wrapper adds no object size padding.

## Dependencies
The header depends on `gmock/gmock-spec-builders.h` for `testing::Mock` registration APIs, `gmock/internal/gmock-port.h` for platform macros, plus `<cstdint>` and `<type_traits>`.

## Integration Points
The registration helpers call private `Mock` APIs: `AllowUninterestingCalls`, `WarnUninterestingCalls`, `FailUninterestingCalls`, and `UnregisterCallReaction`. The wrappers are re-exported through `gmock/gmock.h` and are expected to wrap classes using `MOCK_METHOD` directly.

## Risks
The documented limitation is inheritance-sensitive: mock methods inherited from a base class may not be affected by the wrapper on some compilers. Nesting wrappers is rejected. The implementation relies on empty base optimization, with a Windows-specific `__declspec(empty_bases)` hook to preserve layout expectations.

## Test/Build Signals
Useful tests assert `Mock::IsNice`, `IsNaggy`, and `IsStrict`, verify warning/error behavior for uninteresting calls, check constructor forwarding, and compile-check rejection of nested strictness modifiers. ABI-sensitive builds should watch the size static assertions.
