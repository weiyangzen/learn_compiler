# Research: sources/llvm-project/mlir/include/mlir/Dialect/UB/IR/UBOpsInterfaces.td

## Purpose
Declares the UB dialect poison attribute interface.

## Important APIs/data structures
Defines `PoisonAttrInterface` in namespace `mlir::ub`. It has no methods currently, but provides `constBuilderCall` using `PoisonAttr::get($_builder.getContext())` so it can be used as a `DefaultValuedAttr`.

## Control flow
No executable logic. The generated interface enables type-erased recognition of poison attributes and default attribute construction.

## Dependencies
Includes `OpBase.td`.

## Integration points
Implemented by `PoisonAttr` in `UBOps.td` and consumed by `UBMatchers.h` and `ub.poison`'s default-valued `value` attribute.

## Risks
Because the interface has no methods, all semantic distinction is by membership in the interface. Future partial poison attrs must implement this interface and preserve the default builder expectations.

## Test/build signals
Generated attr interface headers and compilation of `UBOps.h` validate TableGen output. Matcher tests verify `isa<PoisonAttrInterface>` works for poison attributes.
