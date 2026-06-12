# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_async_fn.rs

## Purpose
This file implements `MANUAL_ASYNC_FN`, detecting functions that manually return `impl Future<Output = T>` with a single async block body and suggesting `async fn`.

## Important APIs/Data Structures
The lint pass is `ManualAsyncFn`. Helpers include `future_trait_ref`, `future_output_ty`, `captures_all_lifetimes`, `desugared_async_block`, and `suggested_ret`.

## Control Flow
`check_fn` skips already-async functions, requires an opaque return type bounded by `Future`, extracts the associated `Output`, confirms the opaque type captures all function lifetimes, and requires the body to be a block containing only one desugared async block. It then builds multipart suggestions replacing the function header with `async fn` syntax and replacing the outer block with the async block body.

## Dependencies
It depends on HIR function/body/opaque type structures, future lang item resolution, lifetime capture metadata, source-range utilities, return-arrow positioning, and block snippet extraction.

## Integration Points
Standalone late lint pass. It works on items and impl items with visible function headers and visibility spans.

## Risks
Lifetime capture is critical because `async fn` captures lifetimes differently from some manual opaque futures. Source text extraction can fail, in which case no suggestion is emitted. Macro-expanded functions are skipped.

## Test/Build Signals
Tests should cover free functions, impl methods, public/private visibility, unit and non-unit outputs, lifetime capture success/failure, non-Future opaque returns, bodies with extra statements, and macro expansions.
