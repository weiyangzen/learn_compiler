# Research: sources/llvm-project/polly/lib/External/isl/isl_test_python.py

## Purpose
This Python script tests the isl Python bindings for object construction, parameter passing, return values, user data on ids, callbacks, schedule trees, AST generation, spaces, and expression conversion.

## Important APIs/Data Structures
It imports `isl` and uses binding classes such as `val`, `set`, `basic_set`, `union_set`, `id`, `id_list`, `map`, `space`, `schedule_node_*`, `multi_union_pw_aff`, `union_set_list`, `ast_build`, and `ast_expr_op_add`. The helper class `S` validates arbitrary Python user data attached to `isl.id`.

## Control Flow
The file defines a series of `test_*` functions and invokes them at module load. Tests construct objects from strings and Python integers, compare outputs, run callbacks for `foreach`, `foreach_scc`, `every`, schedule traversal, and AST domain hooks, and assert expected counts and types.

## Dependencies
It depends on the Python `isl` module and `sys.maxsize`. It assumes exceptions thrown from Python callbacks propagate through binding callbacks.

## Integration Points
This is the Python analogue of the C++ binding tests, exercising similar workflows in Python syntax and verifying Python-specific user object storage.

## Risks
In `test_every`, the failure-path call is `us.ever_set(fail)` rather than `us.every_set(fail)`, so that branch catches an attribute error instead of callback exception propagation. The script uses top-level asserts, so running with optimized Python would disable checks.

## Test/Build Signals
Successful execution produces no output and exits normally. Assertion failures, missing APIs, or uncaught exceptions signal binding regressions.
