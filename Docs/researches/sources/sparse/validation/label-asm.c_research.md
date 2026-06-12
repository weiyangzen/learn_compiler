# Research: sources/sparse/validation/label-asm.c

## Purpose
`sources/sparse/validation/label-asm.c` is a Sparse validation fixture for label scoping, attributes, and statement-expression integration. The harness names the scenario `Label followed by __asm__`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Macros: `barrier`.
- Functions or callable symbols: `f`, `barrier`.

## Control Flow
The exercised flow includes labels/gotos (labels: 1, `goto`: 1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.
- Volatile accesses must not be optimized away or reordered in ways that invalidate the expected memory-operation sequence.

## Test/Build Signals
- `check-name`: Label followed by __asm__
- Additional harness directives: `check-description`.
