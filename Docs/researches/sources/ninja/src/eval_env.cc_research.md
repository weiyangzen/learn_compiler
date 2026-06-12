# Research: sources/ninja/src/eval_env.cc

## Purpose

Implements Ninja variable evaluation, rule binding lookup, and scoped environment behavior.

## Important APIs/Data Structures

`BindingEnv` manages string bindings, rule ownership, parent lookup, and fallback lookup. `Rule` stores named `EvalString` bindings and phony state. `EvalString` stores raw/special token sequences with a single-token optimization.

## Control Flow

Variable lookup checks current bindings, then parent scopes. Edge fallback lookup checks edge-local binding, then evaluates rule binding in the edge environment, then parent. `EvalString::Evaluate` concatenates raw text and environment lookups; `Unparse` and `Serialize` expose parsed form.

## Dependencies

Depends on `eval_env.h` and assertions; uses STL maps, vectors, strings, and `unique_ptr` declared in the header.

## Integration Points

Used by manifest parsing, edge command expansion in `graph.cc`, and dyndep parser version/restat evaluation.

## Risks

Recursive variable behavior is partly enforced by `EdgeEnv` in `graph.cc`, so this layer assumes callers provide suitable `Env` implementations. Reserved bindings must stay aligned with parser/build semantics.

## Test/Build Signals

Covered indirectly by parser and graph tests for rule variables, build overrides, command expansion, dyndep values, and phony rules.
