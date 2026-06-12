# Research: sources/llvm-project/mlir/include/mlir/TableGen/Trait.h

## Purpose
Wraps ODS trait definitions so generators can distinguish native C++ traits, predicate traits, internal generator traits, and interface traits.

## Important APIs/Data Structures
`Trait` stores a kind and TableGen record. `Trait::create` builds the right wrapper from an initializer. `NativeTrait` exposes fully qualified trait name, structural-op trait flag, and extra concrete class declarations/definitions. `PredTrait` exposes predicate template and summary. `InternalTrait` exposes generator-internal trait name. `InterfaceTrait` exposes the interface, generated trait name, declaration policy, and always-declared methods.

## Control Flow
Generators parse the trait list on an op, create typed trait wrappers, classify them by `Kind`, then emit base classes, verifier predicates, interface declarations, and extra class snippets as needed.

## Dependencies
Depends on LLVM `StringRef`, TableGen `Init`/`Record`, and the TableGen interface wrapper. It relies on TableGen class hierarchy conventions for each trait kind.

## Integration Points
Used throughout ODS op/class generation, interface method declaration, generated verifiers, structural trait handling, and side-effect trait wrapping.

## Risks
Trait strings often name C++ classes or snippets; typos appear as generated-code failures. Interface declaration policy must stay consistent with generated external model and op class methods.

## Test/Build Signals
Signals include ODS codegen tests for native, predicate, internal, and interface traits; compilation of generated op classes; and verifier tests for predicate traits.
