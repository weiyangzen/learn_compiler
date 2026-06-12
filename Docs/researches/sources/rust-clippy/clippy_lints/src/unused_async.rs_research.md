# Research: sources/rust-clippy/clippy_lints/src/unused_async.rs

## Purpose
Defines `UNUSED_ASYNC`, finding async functions that contain no await in their own body.

## Important APIs/Data Structures
`UnusedAsync` stores async fns used as values and pending lint records. `AsyncFnVisitor` tracks awaits with async nesting depth; helpers include `is_default_trait_impl` and `async_fn_contains_todo_unimplemented_macro`.

## Control Flow
The pass inspects async function bodies, records those without direct awaits, notes awaits inside nested async blocks, tracks local async functions referenced as values, and reports remaining candidates after crate traversal while avoiding trait/default/stub cases.

## Dependencies
Uses HIR visitors, coroutine/async desugaring markers, local def-id sets, trait-method checks, todo/unimplemented detection, and late lint diagnostics.

## Integration Points
Registered as a late lint pass with state accumulated across function visits and finalized after enough usage information is known.

## Risks
Async functions used as first-class values may require the async signature even without awaits. Nested async blocks are not direct awaits and need explanatory notes rather than suppressing all diagnostics.

## Test/Build Signals
Test async fns with no awaits, direct awaits, awaits only in nested async blocks, trait/default impl methods, functions used as values, todo/unimplemented stubs, closures, and post-crate reporting.
