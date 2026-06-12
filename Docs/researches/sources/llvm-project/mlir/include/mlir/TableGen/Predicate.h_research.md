# Research: sources/llvm-project/mlir/include/mlir/TableGen/Predicate.h

## Purpose
Wraps logical predicates described in TableGen so constraints and traits can render verifier/matcher conditions as C++ code.

## Important APIs/Data Structures
`Pred` is the base wrapper with null-predicate handling, condition rendering, location access, and pointer-based equality/hash. `CPred` wraps a raw C expression. `CombinedPred` composes child predicates through a combiner. `SubstLeavesPred` rewrites leaf predicate expressions, and `ConcatPred` adds prefix/suffix text around composed conditions.

## Control Flow
Consumers construct a predicate from a TableGen `Record` or `Init`, test whether it is combined, and call `getCondition()`. Combined predicates recursively collect children and apply the combiner-specific rendering behavior.

## Dependencies
Depends on MLIR LLVM support aliases, LLVM TableGen `Init`, `ListInit`, `Record`, `SMLoc`, hashing, and standard strings/vectors. The implementation relies on TableGen predicate class hierarchy names.

## Integration Points
Used by operand/type/property constraints, op traits, rewrite pattern leaves, and generated verifier code. It is a small but important link from declarative ODS constraints to emitted C++ predicates.

## Risks
Predicates are string templates, so malformed C++ or incorrect placeholder substitution is not type-checked until generated code compiles. Null predicates must be interpreted consistently by callers as true or absent depending on context.

## Test/Build Signals
Signals include generated verifier compilation and tests for combined predicates, substitution predicates, diagnostic locations, and constraints that mix CPred and higher-level wrappers.
