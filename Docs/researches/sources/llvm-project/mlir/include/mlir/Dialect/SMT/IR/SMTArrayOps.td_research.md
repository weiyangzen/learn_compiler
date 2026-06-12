# Research: sources/llvm-project/mlir/include/mlir/Dialect/SMT/IR/SMTArrayOps.td

## Purpose
Defines SMT dialect array operations corresponding to SMT-LIB ArrayEx theory constructs.

## Important APIs/Data Structures
Declares base `SMTArrayOp` and operations `smt.array.store`, `smt.array.select`, and `smt.array.broadcast`. Type constraints tie array domain type to indices, range type to stored/selected values, and store result type to input array type.

## Control Flow
Array ops are pure SSA value operations. `store` returns a new array with one index updated, `select` reads a value at an index, and `broadcast` constructs a constant array whose every index has the same value.

## Dependencies
Includes SMT dialect, SMT attributes, SMT types, and side-effect interfaces.

## Integration Points
Generated ops integrate SMT array semantics with parsers/printers and transformations that lower or export MLIR SMT IR to SMT-LIB.

## Risks
The operations model immutable SMT arrays, not mutable memory. Domain/range mismatches must be rejected; otherwise exported formulas are ill-sorted. Broadcast represents universal equality semantics and may need special target support.

## Test/Build Signals
TableGen generation and C++ compilation are build signals. Tests should verify type matching, assembly forms like `%array[%idx]`, pure memory effects, and SMT-LIB export semantics for store/select/broadcast.
