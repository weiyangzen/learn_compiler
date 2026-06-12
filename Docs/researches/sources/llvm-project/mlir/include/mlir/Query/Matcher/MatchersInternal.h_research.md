# Research: sources/llvm-project/mlir/include/mlir/Query/Matcher/MatchersInternal.h

## Purpose
This header defines the dynamic matcher core used by mlir-query. It wraps concrete matcher function objects behind a reference-counted interface and provides variadic matcher combinators such as all-of and any-of.

## Important APIs/Data Structures
- `has_simple_match` and `has_bound_match` detect whether a matcher type supports `match(Operation *)` or `match(Operation *, SetVector<Operation *> &)`.
- `MatcherInterface` is the reference-counted virtual base with simple and bound match methods.
- `MatcherFnImpl<MatcherFn>` adapts a concrete matcher object to `MatcherInterface`.
- `VariadicMatcher<Func>` stores inner `DynMatcher`s and applies a variadic operator function.
- `DynMatcher` owns an intrusive reference-counted matcher implementation and optional function name metadata.
- `VariadicOperatorMatcher` and `VariadicOperatorMatcherFunc` provide typed construction of variadic combinators.

## Control Flow
Concrete matcher constructors produce matcher function objects. `DynMatcher::constructDynMatcherFromMatcherFn` wraps them in `MatcherFnImpl`. Calls to `DynMatcher::match` dispatch to the implementation and either use the simple or bound matcher method if it exists. Variadic matchers call `allOfVariadicOperator` or `anyOfVariadicOperator` with optional matched-operation collection.

## Dependencies
The header depends on MLIR IR matcher utilities, operations, LLVM intrusive reference counting, `SetVector`, standard tuples/vectors, and numeric limits. It forward-declares `DynMatcher` where needed for internal variadic operator functions.

## Integration Points
`Marshallers.h` constructs `DynMatcher` values from registry functions. `SliceMatchers.h` supplies concrete matcher types that can participate through the detected `match` methods. Query execution and `MatchFinder` call the dynamic match methods without depending on concrete matcher classes.

## Risks
A matcher that only implements one match signature silently returns false for the other path. Variadic matcher conversion copies or moves `DynMatcher` objects; ownership and reference-counting behavior must remain correct. The declared internal variadic operator functions must preserve matched-operation semantics consistently across all-of and any-of.

## Test/Build Signals
Tests should cover simple-only matchers, bound-only matchers, matchers supporting both signatures, all-of and any-of behavior, matched operation propagation, function name metadata, and reference-counted copy behavior. Build signals include registry and finder compilation.
