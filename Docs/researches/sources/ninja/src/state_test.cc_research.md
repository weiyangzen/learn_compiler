# Research: sources/ninja/src/state_test.cc

## Purpose
Tests basic `State` graph construction and command evaluation.

## Important APIs/Data Structures
- `State`, `Rule`, `EvalString`, `Edge`, and `Node`.
- `state.bindings_.AddRule`, `AddEdge`, `AddIn`, `AddOut`, and `GetNode`.

## Control Flow
The test creates a `cat` rule with `$in` and `$out`, adds an edge with two inputs and one output, evaluates the command, and checks initial dirty state for all nodes.

## Dependencies
Depends on `graph.h`, `state.h`, and `test.h`.

## Integration Points
Provides a small direct check of the same graph primitives populated by `ManifestParser`.

## Risks
Coverage is intentionally narrow; it does not test pools, defaults, duplicate outputs, root selection, or reset behavior.

## Test/Build Signals
Passing `State.Basic` signals that state graph wiring is sufficient for command evaluation and default node cleanliness.
