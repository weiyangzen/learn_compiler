# Research: sources/llvm-project/mlir/lib/Dialect/Transform/TuneExtension/TuneExtensionOps.cpp

## Purpose
Implements tuning operations for the Transform dialect, chiefly `KnobOp` and `AlternativesOp`, allowing transform scripts to encode configurable choices.

## Important APIs/data structures
`KnobOp` produces parameter handles and reads payload. It resolves only when a `selected` attribute is present. `AlternativesOp` implements region branching interfaces, parses/prints selected region syntax, executes one selected alternative region, and forwards yielded mappings to parent results.

## Control Flow
`KnobOp::apply` sets result params from `selected` or fails for unresolved nondeterminism. `AlternativesOp::apply` resolves selection from either an integer attribute or a parameter containing one integer attribute, validates the region index, enters a transform state region scope, applies operations until the terminator, forwards terminator operands, and returns success or failure. Verifiers check selected values, terminators, result counts, and type equality.

## Dependencies
Depends on transform ops/interfaces, operation assembly parsing/printing, control-flow interfaces, generated op definitions, and LLVM debug support.

## Integration Points
These ops integrate with transform interpretation and region-branch analysis. `AlternativesOp` uses `TransformState` scopes and `detail::forwardTerminatorOperands` to connect nested transform effects to outer results.

## Risks
Unresolved choices are definite failures, so production use must supply selected attributes or params. Region effects are not fully forwarded yet, as noted by the TODO. Parameter-based selection must be exactly one integer attribute.

## Test/build signals
Tests should cover selected knob validation, unresolved knob failure, alternatives parsing with integer and param selection, out-of-range regions, type mismatches at `transform.yield`, and silenceable failure result clearing.
