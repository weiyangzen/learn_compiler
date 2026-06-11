# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyReduceToAnyAllTrue.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyReduceToAnyAllTrue.cpp`
- Purpose: IR `FunctionPass` that canonicalizes certain vector reductions into Wasm SIMD `anytrue` / `alltrue` intrinsics.
- Important symbols/config: pass `WebAssemblyReduceToAnyAllTrue`; caches whether a module contains `vector_reduce_or` / `vector_reduce_and`; matches with `PatternMatch`.
- Dependencies/integration: requires `SIMD128` support from `WebAssemblySubtarget`; emits `Intrinsic::wasm_anytrue` or `Intrinsic::wasm_alltrue`.
- Behavior notes: rewrites `reduce.or(X) != 0` to `anytrue(X) != 0` and `reduce.and(zext(icmp ne X, 0)) != 0` to `alltrue(X) != 0`, then deletes now-dead original intrinsics.
- Risks/study notes: matching is intentionally narrow; only one-use reduce intrinsics are transformed. The module-level cache avoids rescanning but depends on module pointer identity, not invalidation.
