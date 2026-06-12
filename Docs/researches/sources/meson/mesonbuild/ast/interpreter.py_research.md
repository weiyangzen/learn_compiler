# Research: sources/meson/mesonbuild/ast/interpreter.py

## Purpose

This file implements `AstInterpreter`, a partial Meson AST evaluator used by rewrite and introspection-style tooling rather than by normal project configuration. It walks Meson parser nodes, tracks approximate variable values, records dataflow between AST nodes, and returns `UnknownValue` when runtime behavior cannot be known statically. It also defines lightweight introspection stand-ins for files, dependencies, and build targets.

## Important APIs/Data Structures

- `IntrospectionFile` stores `subdir` plus relative file name and can resolve to an absolute path with `to_abs_path()`.
- `IntrospectionDependency` and `IntrospectionBuildTarget` are `MesonInterpreterObject` dataclasses mirroring runtime dependency and target objects for AST-only analysis.
- `DataflowDAG` stores bidirectional edges from value-producing nodes to value-consuming nodes. `reachable()` and `find_all_paths()` support downstream analyses that need to trace how assignments, arguments, and generated unknowns influence later nodes.
- `is_ignored_edge()` filters out edges from method calls and most function calls during graph traversal, preserving special handling for `files()` and `get_variable()`.
- `AstInterpreter` extends `InterpreterBase` with `cur_assignments`, `all_assignment_nodes`, `dataflow_dag`, `funcvals`, a `tainted` flag, predefined variables, and a broad `funcs` map where unsupported Meson functions normally return `UnknownValue`.

## Control Flow

Construction initializes interpreter state and registers AST-safe handlers for common Meson functions. `load_root_meson_file()` delegates parsing to the base class, then applies any configured visitors to the root AST.

Evaluation is conservative. `evaluate_statement()` first adds dataflow edges from child expressions into the current node, then handles identifiers by connecting them to the current known variable value. Most expression evaluators recursively evaluate their children. `function_call()` delegates to `InterpreterBase` and caches non-`None` return values in `funcvals`; `method_call()` evaluates the source object, resolves its static value if possible, invokes the corresponding holder method for primitive values, and records the result.

Variable tracking is path-sensitive only to a limited nesting stack. `assignment()` records the current node as the variable value. `evaluate_plusassign()` synthesizes an `ArithmeticNode` representing old value plus new value when possible. `evaluate_if()` evaluates every branch, then collapses branch-local candidate values to a new `UnknownValue` when multiple possible assignments exist. `evaluate_foreach()` marks variables that may be assigned in the loop as unknown before and after evaluating the loop body.

`node_to_runtime_value()` is the main conversion API. It converts literals, arrays, dicts, arithmetic, comparisons, boolean operations, indexing, ternaries, function/method return nodes, and known assignment references into approximate runtime values. When static evaluation is unsafe or machine-dependent it propagates `UnknownValue`.

## Dependencies

The interpreter depends heavily on `mesonbuild.mparser` node classes, `interpreterbase` control exceptions and value sentinels, primitive holder classes from `mesonbuild.interpreter`, `mesonlib`, `mlog`, and `environment`. It also imports `flatten` from interpreter helpers and uses `Path`, `defaultdict`, `dataclass`, and `itertools` from the standard library.

## Integration Points

`AstInterpreter` is the superclass for `IntrospectionInterpreter` in `ast/introspection.py`. It also integrates with visitor implementations from `ast/visitor.py` through the optional `visitors` constructor parameter. The `func_files()`, `func_set_variable()`, `func_get_variable()`, `func_unset_variable()`, and `func_subdir()` handlers provide Meson-language integration points that AST tools need for source discovery and variable analysis.

## Risks

- Static evaluation is intentionally incomplete; many supported Meson functions collapse to `UnknownValue`, so downstream tools must tolerate uncertainty.
- `node_to_runtime_value()` assumes identifier nodes have exactly one incoming dataflow source, so malformed graph construction can assert.
- The file evaluates all branches and loop bodies, which is useful for analysis but differs from normal Meson runtime control flow.
- Unknown variable warnings are emitted and converted to `UnknownValue`, so analyses may continue after code that would fail at runtime.
- `set_variable()` with an unknown name taints the interpreter, making future undefined lookups unknown.

## Test/Build Signals

Useful signals are Meson AST rewrite and introspection tests that exercise assignments, `+=`, `if`, `foreach`, `files()`, `get_variable()`, and `set_variable()`. A good build-time smoke test is any command path that parses a `meson.build` without a build directory and inspects targets or dependencies. Failures would likely appear as unexpected `UnknownValue`, assertion failures in dataflow lookup, or changed warning output for undefined variables.
