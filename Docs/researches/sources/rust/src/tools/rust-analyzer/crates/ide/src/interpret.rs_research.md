# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/interpret.rs

## Purpose

This file implements the IDE "Interpret" action for functions, statics, and consts. It evaluates the item under the cursor and renders either the result or a const-eval error.

## Important APIs/Data Structures

- `interpret` is the public crate-internal entry point and returns user-facing text.
- `find_and_interpret` locates the enclosing item, evaluates it, and returns duration plus output.
- `render_const_eval_error` pretty-prints `ConstEvalError`.
- `FilePosition`, `RootDatabase`, `Semantics`, `DefWithBody`, and `DisplayTarget` connect editor position to HIR evaluation.
- Span formatter closures convert file ranges to `file://path:line:col` strings.

## Control Flow

`interpret` delegates to `find_and_interpret`. If no evaluable item is found, it returns `Not inside a function, const or static`. Otherwise it appends a separator and elapsed time to the evaluation output.

`find_and_interpret` parses the file, walks ancestors at the cursor while ignoring macro calls, and selects the nearest function, const, or static item. It resolves that item to `DefWithBody`, builds a span formatter, computes the crate display target, times evaluation, and dispatches to function, static, or const evaluation. Evaluation errors are rendered by `render_const_eval_error`.

## Dependencies

The file uses `hir` evaluation APIs, `ide_db` source database and line index utilities, `std::time`, `stdx::format_to`, syntax ancestor traversal, and AST item casting.

## Integration Points

`Analysis::interpret_function` in `lib.rs` exposes this feature through the public analysis API. Editor integrations call it as the rust-analyzer interpret action.

## Risks

Evaluation can be expensive or fail with const-eval errors, so timing and readable diagnostics are important. The item search deliberately ignores macro calls and only supports function, static, and const items. File URL rendering depends on source-root path lookup and line-index conversion.

## Test/Build Signals

There are no local tests in this file. Build signals come from integration with HIR eval APIs and `Analysis::interpret_function`. Runtime behavior can be checked through the IDE action on functions, statics, or consts.
