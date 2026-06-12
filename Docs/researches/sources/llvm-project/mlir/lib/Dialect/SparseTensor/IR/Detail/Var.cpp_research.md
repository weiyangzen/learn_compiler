# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/IR/Detail/Var.cpp

## Purpose

`Var.cpp` implements variable printing, rank validation, variable-set mutation, and parser-time variable environment management for sparse tensor dimension/level maps. It backs the `Var`, `Ranks`, `VarSet`, `VarInfo`, and `VarEnv` declarations used by `DimLvlMapParser`.

## Important APIs/data structures

- `Var::str()`, `print()`, and `dump()` format variables as `sN`, `dN`, or `lN`.
- `Ranks::operator==()` and `Ranks::isValid(DimLvlExpr)` validate rank compatibility of affine expression references.
- `VarSet` constructs per-kind bitsets and supports `contains()` and `add()` overloads for variables, sets, and dimension/level expressions.
- `VarInfo::setNum()` finalizes the numeric binding for a named variable.
- `VarEnv::lookup()`, `create()`, `lookupOrCreate()`, `bindVar()`, `bindUnusedVar()`, `emitErrorIfAnyUnbound()`, and `getRanks()` implement incremental parser state.

## Control Flow

Printing dispatches from a variable kind to its character prefix. Rank validation computes the largest affine dim and symbol position referenced by an expression, then compares those maxima with the appropriate symbol and opposite-side variable ranks.

The parser environment separates name discovery from numeric binding. `lookupOrCreate()` applies `Policy::MustNot`, `May`, or `Must`, validates kind consistency for uses, and reports null results for illegal use or redefinition. `bindVar()` assigns the next number for that variable kind and records it on the corresponding `VarInfo`; `bindUnusedVar()` creates anonymous ordered variables for implicit level specs.

`emitErrorIfAnyUnbound()` scans discovered variables after parsing and emits the first unbound-variable diagnostic.

## Dependencies

The file depends on `Var.h`, `DimLvlMap.h`, MLIR affine utilities such as `getMaxDimAndSymbol`, MLIR parser locations/diagnostics, LLVM `SmallBitVector`, `StringMap`, and casting helpers.

## Integration Points

`DimLvlMapParser` relies on `VarEnv` for all variable declarations and uses. `DimLvlMap` uses `Ranks` and `VarSet` to validate expressions and compute printing elision. The textual variable format aligns with sparse tensor encoding attribute parsing and printing in `SparseTensorDialect.cpp`.

## Risks

`VarSet::add(VarSet const&)` uses `&=` on bitvectors despite the method name suggesting union/add; if used as a set union it would instead keep only common bits. The current call sites in this subset do not appear to rely on that overload for map construction, but it is a risk for future users. `VarEnv::create()` has a tight dependence on internal `StringMap` consistency and parser locations; assertion-only checks may hide invalid states in release builds. OOB `VarSet::add(Var)` is documented as undefined/asserting behavior.

## Test/build signals

Signals include parser tests for duplicate identifiers, undeclared identifiers, wrong-kind reuse, implicit level variables, and unbound variables. Assertion-enabled builds help catch OOB variable numbers and repeated binding. Print tests should confirm stable `s/d/l` variable formatting.
