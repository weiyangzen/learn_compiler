# Research: sources/rust-clippy/clippy_lints/src/redundant_closure_call.rs

## Purpose
This file implements `REDUNDANT_CLOSURE_CALL`, which detects closures called immediately where they are defined and closures assigned then called once in the following statement.

## Important APIs/Data Structures
`ReturnVisitor` prevents rewriting closures containing `return` or `?`. `find_innermost_closure` walks nested closure bodies up to the number of chained calls. `get_parent_call_exprs` finds the outermost call expression. The block-level check defines `ClosureUsageCount` to ensure a named closure is called only once.

## Control Flow
`check_expr` recognizes call expressions whose receiver is a closure expression, walks outward through chained calls, finds the innermost safe closure body, and emits a replacement suggestion for zero-argument closures. It has special handling for async closures and block bodies. `check_block` finds `let closure = ...; closure_call = closure();`-style immediate single-use closures and emits a lint without a rewrite.

## Dependencies
The lint depends on HIR visitors, parent-expression lookup, closure/coroutine metadata, type asyncness, source suggestions, macro expansion metadata, and nested body visiting.

## Integration Points
It is a standalone late pass. It must cooperate with rustc desugaring for async closures and macro expansion contexts to avoid suggesting changes across unrelated generated code.

## Risks
Inlining a closure with `return` or `?` can change control flow, so those are rejected. Macro contexts, async closure wrapping, call chains, and argument-bearing closures are higher-risk and treated conservatively.

## Test/Build Signals
Tests should cover zero-arg closures, nested closure call chains, closures with returns or `?`, async closures, macro-origin closures, single-use named closures, and multiple closure uses. Build signals include HIR closure and coroutine enum changes.
