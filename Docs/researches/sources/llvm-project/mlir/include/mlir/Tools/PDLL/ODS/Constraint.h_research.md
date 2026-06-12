# Research: sources/llvm-project/mlir/include/mlir/Tools/PDLL/ODS/Constraint.h

## Purpose

`Constraint.h` models ODS constraints imported for PDLL use. It gives PDLL a compact view of attribute and type constraints defined outside PDLL.

## Important APIs and Data Structures

- `Constraint` stores unique `name` and human-oriented `summary`.
- `getDemangledName()` provides lossy friendly output for diagnostics/logging.
- `AttributeConstraint` adds `getCppClass()` for the underlying C++ attribute class.
- `TypeConstraint` adds `getCppClass()` for the underlying C++ type class.
- Constructors are protected/private and exposed to `ods::Context`.

## Control Flow

ODS import code inserts constraints into `Context`, which constructs the specific constraint objects and returns stable references. PDLL parsing and completion can then look up constraints by name and use summaries or C++ class names for diagnostics and code generation.

## Dependencies

The header depends on MLIR support aliases and LLVM small-vector/string-map headers, plus standard strings.

## Integration Points

`Context.h` owns inserted constraints. `Operation.h` attaches these constraints to operation attributes, operands, and results. PDLL AST constraint declarations can refer to this ODS metadata during semantic checking.

## Risks

The demangled name is explicitly non-unique and must not be used as a lookup key. Constraint objects store copied strings but are non-copyable, so callers should keep references tied to the owning `Context`.

## Test and Build Signals

Signals include ODS import tests that preserve names, summaries, and C++ classes; diagnostics that use demangled names only for display; and PDLL tests resolving attribute/type constraints from imported dialect definitions.
