# Research: sources/rust/src/tools/clippy/clippy_lints/src/large_stack_arrays.rs

## Purpose
This file implements `LARGE_STACK_ARRAYS`, a performance lint that reports local array expressions whose total size exceeds the configured array threshold. It encourages heap allocation for arrays that may put excessive pressure on the stack.

## Important APIs/Data Structures
The pass is `LargeStackArrays`, configured by `Conf::array_size_threshold`. It tracks `const_item_counter` to avoid linting arrays inside const item bodies. It checks `ExprKind::Array` and `ExprKind::Repeat`, computes element count and element layout size, and uses `might_be_expanded` to control help output for macro/proc-macro code.

## Control Flow
The pass increments const-item depth when entering const items and decrements it on exit. During expression checking, it skips const contexts, `vec!` macro origins, static item parents, and arrays that are below threshold or have unknown length/layout. For oversized local arrays, it ignores dummy spans from generated libtest code, then emits a lint. If the expression is not macro-expanded, it adds help suggesting `vec![...].into_boxed_slice()`.

## Dependencies
Dependencies include HIR item/expression traversal, typeck array types, layout queries, Clippy macro/source helpers, proc-macro detection, and diagnostic emission.

## Integration Points
`lib.rs` registers `LargeStackArrays::new(conf)` as a late pass. The pass shares the same array-size threshold used by large const arrays but applies it to local stack allocation expressions.

## Risks
Macro-origin detection is conservative and may suppress suggestions even when a human rewrite is possible. The lint can only analyze statically known array sizes and element layouts. It intentionally does not lint static item initializers or const item contexts.

## Test/Build Signals
Tests should cover repeat and literal arrays, arrays under/over threshold, `vec!` macro suppression, static and const contexts, dummy spans from test harness generation, and macro/proc-macro suggestion suppression. Build signals are layout query success and HIR parent iteration behavior.
