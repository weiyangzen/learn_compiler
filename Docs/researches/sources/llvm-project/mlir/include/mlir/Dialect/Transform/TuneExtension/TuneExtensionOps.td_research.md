# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/TuneExtension/TuneExtensionOps.td

## Purpose
Declares tuning-oriented Transform dialect operations for unresolved or selected schedule choices.

## Important APIs/data structures
Defines `transform.tune.knob` and `transform.tune.alternatives` in namespace `mlir::transform::tune`. `KnobOp` has a name, option set, optional selected attribute, and param result. `AlternativesOp` has a name, optional selected region by attr or param, variadic transform results, and variadic single-block regions.

## Control flow
`KnobOp` fails until a selected option is provided; when selected, it returns that option as a transform param. `AlternativesOp` fails until a selected region is provided; when selected, it substitutes the chosen region and forwards its yielded results.

## Dependencies
Includes Transform dialect/interfaces, control-flow and side-effect interfaces, builtin attributes, and common attribute constraints.

## Integration points
Supports autotuning/search systems that rewrite or annotate Transform IR with selected knobs and regions before interpretation.

## Risks
Unresolved nondeterministic choices intentionally fail at runtime. Verifiers must ensure selected values are valid, especially `selected` membership in array options and region index bounds.

## Test/build signals
Tests should cover unresolved failure, selected success, invalid selected option, selected-region attr/param forms, region branch interface behavior, and result type forwarding.
