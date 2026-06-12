# Research: sources/rust/src/tools/clippy/clippy_lints/src/unused_async.rs

## Purpose
This lint finds async functions that contain no `.await` in their own async body and therefore may not need to be async.

## Important APIs/Data Structures
The pass is `UnusedAsync` with `async_fns_as_value: LocalDefIdSet` and `unused_async_fns: Vec<UnusedAsyncFn>`. `AsyncFnVisitor` tracks `found_await`, `await_in_async_block`, and `async_depth`.

## Control Flow
`check_fn` records async non-trait, non-default-trait, non-stub functions whose body visitor finds no await at async depth 1. `check_path` records local async functions used as values rather than immediately called, since removing async could break those uses. `check_crate_post` emits diagnostics only for recorded functions not used as values, optionally noting awaits inside nested async blocks.

## Dependencies
It depends on HIR function/closure/coroutine representations, yield sources for await, trait-method detection, todo/unimplemented stub detection, local def-id sets, nested body visiting, and post-crate linting.

## Integration Points
This standalone `LateLintPass` delays diagnostics until `check_crate_post` so it can account for path uses across the crate.

## Risks
Asyncness can be part of API shape even without awaits, especially when functions are passed as values or satisfy trait/default method contracts; the pass suppresses several of these cases but cannot model every external convention.

## Test/Build Signals
Tests should cover async functions with no await, awaits at top level, awaits inside nested async blocks, trait methods, default trait impls, async functions used as values, immediately called async functions, todo/unimplemented stubs, and macro spans. Build risk is high around coroutine HIR representation.
