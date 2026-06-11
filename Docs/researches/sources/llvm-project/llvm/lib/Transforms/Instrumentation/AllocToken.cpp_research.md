# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/AllocToken.cpp

Source group: `group-006664-98b0fdf49222`
Grouped report: `Docs/researches/groups/group-006664-98b0fdf49222_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/AllocToken.cpp`
Purpose: instruments allocation calls so each allocation site carries a token ID, either as an extra argument or encoded in the callee name. It also lowers `llvm.alloc_token_id` intrinsics to constants.

Important symbols/configuration:
- Hidden CLI options: `alloc-token-prefix`, `alloc-token-max`, `alloc-token-fast-abi`, `alloc-token-extended`, `alloc-token-cover-replaceable-new`, `alloc-token-fallback`.
- `resolveOptions()` merges pass options with module flags (`alloc-token-mode`, `alloc-token-max`, `alloc-token-fast-abi`, `alloc-token-extended`) and then command-line overrides.
- Token generation modes are modeled as small strategy classes behind `std::variant`: `IncrementMode`, `RandomMode`, `TypeHashMode`, `TypeHashPointerSplitMode`.
- `getAllocTokenMetadata()` expects `!alloc_token` metadata shaped as `!{<type-name>, <contains-pointer>}` or the equivalent intrinsic payload.
- `replaceAllocationCall()` preserves `call` vs `invoke`, metadata, attributes, calling convention, and tail-callness where applicable.

Dependencies/integration role:
- Uses `TargetLibraryInfo`, `MemoryBuiltins::isAllocationFn`, `OptimizationRemarkEmitter`, and `Support/AllocToken.h` token helpers.
- Works only on functions marked `sanitize_alloc_token` unless merely lowering intrinsics.
- Default coverage is standard allocation libcalls plus replaceable C++ `operator new`; `Extended` adds non-libcall allocators tagged with `!alloc_token`.
- Replacement symbols are materialized by `getTokenAllocFunction()`, using `__alloc_token_` prefix by default and optionally embedding token IDs in the function name for fast ABI.

Risks:
- Vararg allocators are skipped entirely.
- If metadata is missing or type inference failed, hash-based modes fall back to `ClFallbackToken` and emit optimization remarks; precision depends on frontend metadata quality.
- `FastABI` changes symbol naming rather than signature shape, so runtime/allocator side must provide the exact generated names.
- `shouldInstrumentCall()` only handles direct calls with a resolvable `CalledFunction`; indirect/custom dispatch is untouched unless represented as the intrinsic.

Study notes:
- The core flow is `instrumentFunction()` -> collect candidate `CallBase`/intrinsics -> `replaceAllocationCall()` or `replaceIntrinsicInst()`.
- `ignoreInstrumentableLibFunc()` deliberately excludes `strdup`/`strndup` family even though they allocate.
- Cache keying for replacement callees uses `(LibFunc, token)` only in fast-ABI mode; otherwise token value is runtime data, so one wrapper per `LibFunc` is enough.
