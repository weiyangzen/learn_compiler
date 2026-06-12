# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/mod.rs

## Purpose
This file declares the loop-related Clippy lints and implements the `Loops` late lint pass that dispatches to all loop submodules.

## Important APIs/Data Structures
It declares many lint constants, including the assigned set such as `INFINITE_LOOP`, `ITER_NEXT_LOOP`, `MANUAL_FIND`, `MANUAL_FLATTEN`, `MANUAL_MEMCPY`, `MANUAL_SLICE_FILL`, `MANUAL_WHILE_LET_SOME`, `MISSING_SPIN_LOOP`, `MUT_RANGE_BOUND`, `NEEDLESS_RANGE_LOOP`, `NEVER_LOOP`, `SAME_ITEM_PUSH`, `SINGLE_ELEMENT_LOOP`, `UNUSED_ENUMERATE_INDEX`, `WHILE_FLOAT`, `WHILE_IMMUTABLE_CONDITION`, `WHILE_LET_LOOP`, and `WHILE_LET_ON_ITERATOR`. `Loops` stores configured `msrv` and `enforce_iter_loop_reborrow`.

## Control Flow
`check_expr` first recognizes `higher::ForLoop`, skips macro-expanded bodies, and calls `check_for_loop`; it also runs `never_loop` on block bodies. For non-expanded expressions it checks plain `loop`, `while let` on iterators, `while` conditions, and selected iterator method closures. `check_for_loop` runs `manual_memcpy` first and suppresses several overlapping range-loop lints if it fires, then runs argument, map, range-bound, single-element, same-item, flatten/find, enumerate, and char-index checks.

## Dependencies
The file depends on many local loop submodules, `clippy_config::Conf`, `clippy_utils::higher`, diagnostic-item resolution, Rust HIR loop sources, and `impl_lint_pass`.

## Integration Points
This is the integration hub for the loop lint family. Other Clippy registration code instantiates `Loops::new(conf)`, while submodules rely on lint constants and shared utilities from this module.

## Risks
Ordering is semantically significant: changing it can introduce duplicate diagnostics or less precise suggestions. Macro-expansion filtering is split between for-loop bodies and general expressions. Adding a sublint here requires careful placement around existing suppression behavior.

## Test/Build Signals
Build signals include successful lint declaration registration and compatibility with `LateLintPass`. UI tests should verify cross-lint interactions, especially manual memcpy versus range-loop suggestions and iterator method closure checks.
