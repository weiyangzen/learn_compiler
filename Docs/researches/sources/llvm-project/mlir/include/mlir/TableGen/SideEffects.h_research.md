# Research: sources/llvm-project/mlir/include/mlir/TableGen/SideEffects.h

## Purpose
Wraps TableGen side-effect declarations attached to operation variables and side-effect interface traits.

## Important APIs/Data Structures
`SideEffect` decorates an operator variable with effect name, base effect, interface trait, resource, stage, and full-region behavior. `SideEffectTrait` wraps an interface trait and exposes attached effect decorators plus base effect name.

## Control Flow
ODS processing discovers variable decorators and traits, filters them through `classof`, and emits effect-interface model code that reports resources, stages, and value/region coverage.

## Dependencies
Depends on `Operator.h`, especially `Operator::VariableDecorator`, and on `InterfaceTrait` from the trait system. It also uses MLIR LLVM support aliases.

## Integration Points
Integrated with generated implementations of memory/resource effect interfaces for dialect ops. Downstream analyses and passes query the generated interfaces for side-effect modeling.

## Risks
Incorrect resource or stage strings can compile but mislead analyses about effect ordering or purity. Full-region semantics are especially sensitive for region-owning operations.

## Test/Build Signals
Signals include ODS generation of effect interfaces, effect-interface unit tests, canonicalization/side-effect analysis tests, and compilation of ops with custom resources.
