# Research: sources/llvm-project/mlir/lib/TableGen/Trait.cpp

## Purpose
This file implements MLIR TableGen trait wrappers. It classifies trait records into native, internal, predicate, and interface traits and exposes generated C++ names and extra declaration fragments.

## Important APIs/data structures
`Trait::create()` is the factory from a TableGen `Init`. `Trait` stores a `Kind` and `Record *`. Subclasses implemented here include `NativeTrait`, `InternalTrait`, `PredTrait`, and `InterfaceTrait`. APIs expose fully qualified trait names, structural-op-trait status, extra concrete class declarations/definitions, predicate templates, summaries, wrapped `Interface`, method declaration controls, and always-declared method names.

## Control Flow
The factory casts the initializer to a record and classifies it by TableGen superclass, reporting an error for unknown kinds. Individual getters read record fields and format namespace-qualified names where needed. `InterfaceTrait::getInterface()` constructs an `Interface` wrapper from the same record.

## Dependencies
The file depends on `mlir/TableGen/Trait.h`, `Interfaces.h`, `Predicate.h`, and LLVM TableGen error/record APIs.

## Integration Points
`Operator.cpp` builds the op trait list through `Trait::create()`, expands interface base traits, and consults trait names for type inference and accessor generation. Interface generators use `InterfaceTrait` metadata to decide which methods to declare.

## Risks
Trait classification is coupled to TableGen superclass names. Generated names are string-based, so namespace fields must be correct. The factory's fatal error behavior means unsupported trait records abort generation.

## Test/build signals
Op trait generation tests, interface generation tests, and generated dialect compilation are key signals. Failures include unknown trait errors, missing interface methods, or incorrect generated trait names.
