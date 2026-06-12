# Research: sources/llvm-project/third-party/unittest/googlemock/include/gmock/gmock-more-actions.h

## Purpose
This header supplies GoogleMock's additional variadic action facilities that are not in the core action header. Its main contribution is `ACTION_TEMPLATE`, a macro family for defining actions with explicit template parameters plus value parameters, and `InvokeArgument<N>()`, an action that invokes one of the mock call's callable arguments.

## Important APIs/Data Structures
`ACTION_TEMPLATE(name, template_params, value_params)` expands into an action class template, a factory function named `name`, and a `gmock_Impl::gmock_PerformImpl` body supplied by the macro user. The supporting `GMOCK_INTERNAL_DECL_*`, `LIST_*`, `INIT_*`, and `DEFN_*` macros handle up to ten explicit template parameters and ten value parameters.

`testing::internal::InvokeArgumentAction<index, Params...>` stores invocation parameters in `internal::FlatTuple<Params...>`. `testing::InvokeArgument<index>(params...)` decays and stores those parameters, then later extracts argument `index` from the mock call tuple and invokes it through `internal::InvokeArgument`.

## Control Flow
For `ACTION_TEMPLATE`, macro expansion builds a conversion operator to `::testing::Action<F>`. Parameterless templates use `internal::MakeAction<F, gmock_Impl>()`; value-parameter templates share a `std::shared_ptr<const gmock_Impl>`. For `InvokeArgument`, the action's `operator()` captures the mock call arguments in a `FlatTuple`, obtains the selected callable, unpacks stored parameters, and forwards the callable to `internal::InvokeArgument`.

## Dependencies
The file depends on `gmock/gmock-actions.h` for `Action`, action macro support, `FlatTuple`, and `MakeAction`; `gmock/internal/gmock-port.h` for portability macros; and the custom extension header `internal/custom/gmock-generated-actions.h`.

## Integration Points
It is pulled into the umbrella `gmock/gmock.h`, so test code normally receives these APIs by including `gmock/gmock.h`. Custom callable overloads can be injected through `internal/custom/gmock-generated-actions.h`.

## Risks
The macro layer is highly sensitive to preprocessor behavior and supported arity limits. `InvokeArgument` stores parameters by decayed value unless callers pass reference wrappers, so reference semantics can be surprising. Callable lifetime and value category handling are central to correctness.

## Test/Build Signals
Useful signals are compile-only tests for macro expansion across arities, action conversion tests using typed mock signatures, and runtime tests for `InvokeArgument` with values, `std::ref`, move-only call arguments, and callable argument indexes.
