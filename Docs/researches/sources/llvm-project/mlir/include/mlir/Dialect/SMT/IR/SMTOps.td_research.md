# Research: sources/llvm-project/mlir/include/mlir/Dialect/SMT/IR/SMTOps.td

## Purpose
This file defines the core SMT dialect operations that are not specific to one theory: declarations, constants, solver regions, solver commands, checks, yields, function application, equality/distinctness, if-then-else, boolean logic, and quantifiers.

## Important APIs/Data Structures
`SMTOp` is the generic operation base class for `SMTDialect`. Important operation families include `DeclareFunOp`, `BoolConstantOp`, `SolverOp`, `SetLogicOp`, `AssertOp`, `ResetOp`, `PushOp`, `PopOp`, `CheckOp`, `YieldOp`, `ApplyFuncOp`, `EqOp`, `DistinctOp`, `IteOp`, boolean ops (`NotOp`, `AndOp`, `OrOp`, `XOrOp`, `ImpliesOp`), and quantifier ops (`ForallOp`, `ExistsOp`). Region-carrying ops use traits such as `SingleBlockImplicitTerminator`, `NoRegionArguments`, and `IsolatedFromAbove`. Type constraints use `AnySMTType`, `AnyNonFuncSMTType`, `AnyNonSMTType`, `SMTFuncType`, and `BoolType`.

## Control Flow
The central control-flow model is `smt.solver`, which establishes a solver lifetime region and yields non-SMT values back to enclosing IR. `smt.check` has three regions (`sat`, `unknown`, `unsat`) and executes one depending on solver result. Quantifier operations contain a body region and optional pattern regions. `smt.yield` terminates these regions. The file declares custom or region verifiers for solver, check, equality/distinct, and quantifier correctness.

## Dependencies
The file includes SMT dialect, attributes, and types, plus MLIR enum, op assembly, infer-type, side-effect, and control-flow interfaces. It depends on generated type predicates from `SMTTypes.td` and on operation traits/interfaces from MLIR core. Some referenced array operations are not defined in this file but are part of the wider generated SMT op set.

## Integration Points
These definitions are the common substrate for theory-specific ops in SMT integer and bit-vector files. `ApplyFuncOp` consumes `SMTFuncType`, while `DeclareFunOp` creates symbolic SMT values. `SMTVisitors.h` lists the core ops for generic traversal. Solver export, solver lowering, and region verification are expected to interpret the solver/check/quantifier structure as the executable shape of an SMT script.

## Risks
The solver-region lifetime rule is subtle: SMT values must not enter or escape the `smt.solver` context. `DeclareFunOp` must not be treated as pure because CSE would merge distinct symbolic values. Variadic boolean, equality, and distinct ops require at least two operands despite simple variadic assembly. Quantifier pattern regions must bind and use variables consistently, and `no_pattern` is only valid without explicit patterns.

## Test/Build Signals
Tests should cover parser/printer round trips for solver and check regions, verifier failures for illegal region yields and escaped SMT values, `DeclareFunOp` non-CSE behavior, quantifier body/pattern validation, and equality/distinct operand count/type checks. Build signals are generated op classes, generated region verifier hooks, and successful compilation of custom builder declarations.
