# Research: sources/sparse/expand.h

## Purpose
`expand.h` exposes cost constants used by the expression expansion layer to model side effects, unsafe expressions, and branch/select tradeoffs.

## Important APIs/Data Structures
- `SIDE_EFFECTS` marks expressions/statements that cannot be treated as pure cheap computations.
- `UNSAFE` marks expressions that may be arbitrarily costly or semantically unsafe to fold.
- `SELECT_COST` is the cutoff for rewriting a conditional expression into `EXPR_SELECT`.
- `BRANCH_COST` is the estimated cost of a conditional branch.

## Control Flow
The header has no runtime control flow. `expand.c` includes it and compares accumulated expression costs against `SELECT_COST` and `BRANCH_COST` while recursively expanding AST nodes.

## Dependencies
The header is self-contained and only uses include guards. It is consumed by `expand.c`.

## Integration Points
These constants influence whether logical/conditional expressions become branch-shaped or select-shaped before `linearize.c` emits IR. Any change can affect CFG structure, optimization opportunities, and diagnostics.

## Risks
The numbers are heuristic and not target-specific. Changing them can alter IR generation subtly, especially for conditional expressions with side effects or unsafe dereferences.

## Test/Build Signals
Build signal is compile success for files including `expand.h`. Behavioral signals are IR output differences for ternary/logical expressions and tests that expect branch versus select lowering.
