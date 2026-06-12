# Research: sources/rust-clippy/clippy_lints/src/large_stack_arrays.rs

## Purpose
`large_stack_arrays.rs` implements `LARGE_STACK_ARRAYS`. It reports local array expressions whose total size exceeds the configured threshold and may overflow the stack.

## Important APIs/data structures
`LargeStackArrays` stores the byte threshold, `prev_vec_macro_callsite` as a cache for `vec!` expansion filtering, and `const_item_counter` to avoid linting arrays inside const/static items. `might_be_expanded` decides whether to suppress heap-allocation help because source spans are macro-generated.

## Control flow
`check_item` and `check_item_post` increment/decrement the const/static nesting counter. `check_expr` only runs outside const/static items, matches array and repeat expressions, excludes `vec!` macro expansions, obtains array element count and layout size, confirms no static parent, and compares against the threshold. Dummy spans are ignored. Diagnostics suggest `vec![...].into_boxed_slice()` only when the expression does not appear macro-expanded.

## Dependencies
The lint depends on HIR expression/item traversal, macro backtraces, type and layout queries, source snippets, proc-macro detection, and saturating counters.

## Integration points
`lib.rs` registers `LargeStackArrays::new(conf)` as a late pass. It complements `large_const_arrays` and the broader `large_stack_frames` lint.

## Risks
Macro detection is heuristic and cached by prior `vec!` callsite. Repeat-expression const args from proc macros require extra span checks. Layout failures suppress diagnostics.

## Test/build signals
Tests should cover direct arrays, repeat arrays, threshold boundaries, `vec!` macro exclusions, const/static items, dummy spans from test harness generation, proc macros, and help suppression. Build risks include macro backtrace and layout APIs.
