# Research: sources/llvm-project/llvm/unittests/Transforms/Coroutines/ExtraRematTest.cpp

Source group: `group-007268-f58f5881dc01`
Grouped report: `Docs/researches/groups/group-007268-f58f5881dc01_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Coroutines/ExtraRematTest.cpp`
Purpose: tests coroutine splitting rematerialization policy, especially custom “extra rematerializable” instructions.

Important symbols: `ExtraRematTest` builds a full new-pass-manager analysis stack and parses IR snippets; `ExtraMaterializable` classifies extra instructions as rematerializable, including named calls to `should.remat`; `ExtraCustomABI` subclasses `coro::SwitchABI` to inject that policy. Tests compare default `CoroSplitPass`, callback-based `CoroSplitPass`, and custom-ABI-based behavior by searching for `should.remat` in the split `f.resume` function.

Dependencies/integration: depends on `llvm/Transforms/Coroutines/CoroSplit.h`, `ABI.h`, `PassBuilder`, and inline IR parsed by `parseAssemblyString`. Integration role is to pin extension points for coroutine lowering: pass callback injection and custom ABI generation.

Risks: `getCallByName` assumes direct callees (`getCalledFunction()`), so the test only covers direct-call remat cases. The hand-written IR and block-name assertions are fragile if coroutine splitting renames blocks/functions or changes how rematerialized instructions are placed.

Study notes: compare `Text` vs `TextCoroBeginCustomABI`; the only meaningful semantic difference is `llvm.coro.begin` vs `llvm.coro.begin.custom.abi`. The test demonstrates two supported customization layers: policy callback and ABI subclassing.
