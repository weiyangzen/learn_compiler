# Research: sources/llvm-project/third-party/unittest/googlemock/include/gmock/gmock-function-mocker.h

## Purpose

`gmock-function-mocker.h` implements Google Mock's method-declaration macros, centered on modern `MOCK_METHOD`. It turns a mock method declaration into a real overriding C++ member function, a paired `gmock_<method>` expectation-builder overload, and a mutable `FunctionMocker<Signature>` storage member that records expectations and dispatches calls. The header also keeps the legacy `MOCK_METHODn`, `MOCK_CONST_METHODn`, and calltype/template variants as compatibility wrappers around the same implementation macro.

## Important APIs and Data Structures

- `MOCK_METHOD(...)` is the public variadic macro. It accepts `_Ret`, `_MethodName`, `_Args`, and optional `_Spec`.
- Legacy public macros include `MOCK_METHOD0` through `MOCK_METHOD10`, `MOCK_CONST_METHOD0` through `MOCK_CONST_METHOD10`, `_T` variants, and `_WITH_CALLTYPE` variants.
- `testing::internal::identity_t<T>` preserves difficult return-type syntax, including function-pointer returns, while still allowing the macro to place the return type before the method name.
- `testing::internal::ThisRefAdjuster<Pattern>` computes the correct `this` reference category and constness for forwarding expectation-builder calls on ref-qualified methods.
- Compile-time string helpers `PrefixOf`, `StartsWith`, `EndsWith`, `Equals`, and `ValidateSpec` recognize legal spec tokens when strict spec validation is enabled.
- Core macro internals include `GMOCK_INTERNAL_MOCK_METHOD_ARG_*`, `GMOCK_INTERNAL_MOCK_METHOD_IMPL`, `GMOCK_INTERNAL_SIGNATURE`, `GMOCK_INTERNAL_ASSERT_VALID_SIGNATURE`, and spec scanners such as `GMOCK_INTERNAL_HAS_CONST`, `GMOCK_INTERNAL_GET_NOEXCEPT_SPEC`, `GMOCK_INTERNAL_GET_CALLTYPE_SPEC`, and `GMOCK_INTERNAL_GET_REF_SPEC`.
- `GMOCK_MOCKER_(arity, constness, Method)` creates the per-method `FunctionMocker` member name by incorporating arity, constness, method name, and `__LINE__`.

## Control Flow

`MOCK_METHOD` first pushes warning state and dispatches by variadic arity through `GMOCK_PP_VARIADIC_CALL`. Three-argument forms are normalized to a four-argument form with an empty spec tuple; invalid arities route to a failing `static_assert`. The four-argument path checks that `_Args` and `_Spec` are parenthesized, builds a synthetic function signature from `_Ret` and `_Args`, validates that the signature is a function type with the expected argument count, validates each spec token, and then expands `GMOCK_INTERNAL_MOCK_METHOD_IMPL`.

The implementation macro emits the actual mock method body. On invocation, the method sets the owner and method name on its `FunctionMocker`, forwards all arguments with their deduced function parameter types, and returns `FunctionMocker::Invoke(...)`. It also emits `gmock_<method>(Matcher<Arg>...)`, which registers the owner and returns a `MockSpec<Signature>` configured with the supplied matchers. A second `gmock_<method>` overload using `WithoutMatchers` supports expectation syntax without explicit matcher arguments by applying `ThisRefAdjuster` and injecting `A<Arg>()` matchers.

Legacy fixed-arity macros flow through `GMOCK_INTERNAL_MOCK_METHODN`, which validates a prewritten function signature and calls the same implementation macro with constness and calltype parameters already split out.

## Dependencies

This header depends on `<type_traits>` and `<utility>` for signature validation, forwarding, const/reference calculations, and type transformations. It directly includes `gmock/gmock-spec-builders.h` for `FunctionMocker`, `MockSpec`, matcher placeholders, and expectation-building types; `gmock/internal/gmock-internal-utils.h` for function signature traits; and `gmock/internal/gmock-pp.h` for tuple, variadic, repetition, and token-concatenation preprocessor machinery. It also relies on Google Test warning-control and token-concatenation macros exposed through those includes.

## Integration Points

`MOCK_METHOD` is the front door used by mock classes included through `gmock/gmock.h`. The generated method integrates with `FunctionMocker` call dispatch, `MockSpec` construction, `Matcher<Arg>` arguments, `A<Arg>()` default matchers, and expectation macros such as `EXPECT_CALL` that find the generated `gmock_<method>` overloads. Spec handling maps user syntax such as `const`, `override`, `final`, `noexcept`, `ref(&)`, `ref(&&)`, and `Calltype(...)` into concrete C++ method declaration tokens, so this header is also the bridge between user-facing mock declarations and compiler-visible virtual override signatures.

## Risks

The implementation is preprocessor-heavy and small syntax changes can produce poor diagnostics or invalid C++ only after macro expansion. Signature construction is sensitive to commas in return and argument types, which is why the macro enforces parenthesized argument/spec tuples and offers `identity_t` wrapping. Spec detection must identify exactly one category per token; ambiguous or missed tokens can silently generate the wrong declaration unless compile-time assertions catch them. Ref-qualified and const-qualified methods rely on `ThisRefAdjuster` to avoid selecting an expectation-builder overload with the wrong `this` category. The generated member name includes `__LINE__`, so unusual macro wrapping or multiple mock declarations on the same physical line can create collisions.

## Test and Build Signals

Useful build signals are successful compilation of mock classes using modern and legacy macros across arities zero through ten, methods with comma-containing types, `const`, `override`, `final`, `noexcept`, `Calltype(...)`, and lvalue/rvalue ref qualifiers. Negative compile tests should confirm the intended `static_assert` messages for wrong arity, missing parentheses, invalid spec tokens, and mismatched argument counts. Runtime signals come from expectation tests proving that generated methods set owner/name metadata, forward arguments without unwanted copies, preserve return values, and allow both explicit matcher and matcherless `EXPECT_CALL` forms.
