# Research: sources/llvm-project/polly/lib/External/isl/isl_test_cpp-generic.cc

## Purpose
This file is a shared C++ test body included by both checked and unchecked C++ binding tests. It covers common binding behavior that should hold independent of the error-reporting policy.

## Important APIs/Data Structures
Key test functions include `test_pointer`, `test_constructors`, `test_parameters`, `test_return_obj`, `test_return_int`, `test_return_string`, `test_every_generic`, `test_space`, `construct_schedule_tree`, `test_schedule_tree_generic`, `test_ast_build_generic`, `test_ast_build_unroll`, and `test_ast_build_expr`. It uses configurable macros `IS_TRUE` and `SIZE_VAL` so checked and unchecked callers can normalize boolean and size wrappers.

## Control Flow
The including translation unit supplies assertion behavior and calls selected functions from its `main`. The helper functions build small isl objects from strings, perform binding operations, and assert semantic equality, traversal counts, callback invocation counts, or AST expression shape.

## Dependencies
It assumes the including file already included an isl C++ binding namespace, standard headers, and an `assert` macro. It uses `isl::ctx`, `val`, `set`, `basic_set`, `union_set`, `space`, `schedule_node`, `ast_build`, and AST expression subclasses.

## Integration Points
The include is the main deduplication point between `isl_test_cpp.cc` and `isl_test_cpp-checked.cc`. It also underpins C++17 tests indirectly by using the same binding object semantics.

## Risks
Because it is included as source, it depends on names and macros supplied by the includer. A change that works for unchecked bindings can fail checked bindings if `IS_TRUE` or `SIZE_VAL` semantics are not preserved.

## Test/Build Signals
Failures are surfaced through the includer’s assertion policy. The strongest runtime signals are pointer ownership invariants, exact schedule traversal counts, and the expected AST callback count of 30 when loop unrolling is marked.
