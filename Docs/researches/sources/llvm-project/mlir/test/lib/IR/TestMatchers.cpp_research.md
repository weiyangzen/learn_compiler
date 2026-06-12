# Research: sources/llvm-project/mlir/test/lib/IR/TestMatchers.cpp

## Purpose
This file tests MLIR C++ matcher utilities for operation shape, operands, constants, attributes, named operations, and UB poison values.

## Important APIs/Data Structures
- `TestMatchers` is an `InterfacePass<FunctionOpInterface>` registered as `test-matchers`.
- It uses `m_Op`, `m_Any`, `m_Val`, `m_Constant`, `m_Attr`, and `ub::m_Poison`.
- Helper `countMatches` walks a function and counts operations matching a matcher object.

## Control Flow
`runOnOperation` dispatches by function name: `test1` counts nested arithmetic patterns and argument-bound patterns, `test2` binds a constant in the last operation, `test3` tests operation-name and attribute binding, and `test4` counts poison matches.

## Dependencies
The file depends on Arith dialect ops, UB matchers, builtin ops, generic IR matchers, function interfaces, and pass support.

## Integration Points
The pass is used by lit tests that name functions `test1` through `test4` and check the printed match counts or bound values.

## Risks
Several tests assume function shape, including three arguments for `test1` and a non-terminator last operation for `test2`/`test3`. Assertions may fire on malformed test input.

## Test/Build Signals
Expected signals are deterministic `Pattern ... matched N times` lines and bound constant or fastmath values for selected functions.
