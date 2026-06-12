# Research: sources/llvm-project/mlir/lib/Bindings/Python/IRAffine.cpp

## Purpose
`IRAffine.cpp` binds MLIR affine expressions, affine maps, and integer sets into the Python `ir` module. It provides construction, arithmetic syntax, printing, capsule interop, downcasting, list-like result/constraint views, and replacement/composition utilities.

## Important APIs/data structures
- `PyConcreteAffineExpr` is a CRTP base for concrete affine expression wrappers with checked casting from generic `PyAffineExpr`.
- Concrete expression classes include constants, dims, symbols, binary expressions, add, mul, mod, floor-div, and ceil-div.
- `PyAffineExpr` exposes Python operators, factory methods, `compose`, `shift_dims`, `shift_symbols`, `simplify_affine_expr`, context access, dump, hash/equality, and capsule interop.
- `PyAffineMapExprList` is a sliceable view over affine map results.
- `PyAffineMap` exposes factory methods for arbitrary, constant, empty, identity, minor identity, and permutation maps, plus submap, replacement, compression, and shape properties.
- `PyIntegerSetConstraint` and `PyIntegerSetConstraintList` expose integer-set constraints and equality flags.
- `PyIntegerSet` exposes construction, empty set creation, replacement, canonical-empty testing, dimension/symbol counts, and constraints.

## Control Flow
Module population binds generic classes first, then concrete downcast classes and list views. Construction helpers call MLIR C affine APIs with the owning context. Arithmetic operators synthesize affine expression nodes, including constant overloads and subtraction as addition of a negated expression. Sequence conversion uses `pyListToVector` to cast Python objects and produce useful errors. Downcasting checks concrete C predicates in priority order and returns the most specific Python wrapper.

Affine map and integer set APIs validate Python-side invariants such as permutation validity, submap bounds, non-empty integer-set constraints, and replacement expression counts before calling the C API. Capsule methods convert to/from MLIR Python C API capsules.

## Dependencies
- `mlir-c/AffineExpr.h`, `mlir-c/AffineMap.h`, and `mlir-c/IntegerSet.h` supply the C APIs.
- `IRCore.h`, `NanobindUtils.h`, and Python interop headers supply wrapper bases, slice support, printing accumulation, contexts, and capsules.
- Standard containers support temporary conversion vectors and permutation validation.

## Integration Points
The affine bindings are used directly by Python IR builders, attribute bindings (`AffineMapAttr`, `IntegerSetAttr`), Linalg helpers, sparse tensor encodings, and any dialect APIs accepting affine maps or expressions. They also participate in MLIR Python C API interop through capsule attributes.

## Risks
- Hashing uses raw pointer identity; this matches uniqued MLIR storage but depends on context lifetime.
- `get_major_submap` and `get_minor_submap` reject `nResults >= numResults`, so requesting the full map is treated as out of bounds.
- Integer-set equality flags use a `vector<char>` cast to `bool *`, which assumes compatible representation for the C API call.
- Sequence conversion errors can originate from nanobind casts or null-like expressions and are rewrapped as runtime errors.
- Context consistency is generally delegated to the C API.

## Test/build signals
Tests should cover expression factories/operators, downcasting, compose/shift/simplify, affine map constructors and invalid permutations, submap bounds, integer-set construction/replacement validation, sliceable result/constraint views, string/repr output, hashing/equality, and capsule round-trip. Build failures indicate affine C API or wrapper declaration drift.
