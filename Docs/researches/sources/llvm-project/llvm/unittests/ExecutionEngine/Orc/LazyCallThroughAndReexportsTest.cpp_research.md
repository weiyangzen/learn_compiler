# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/LazyCallThroughAndReexportsTest.cpp

Source group: `group-007243-8ace3073bd55`
Grouped report: `Docs/researches/groups/group-007243-8ace3073bd55_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/LazyCallThroughAndReexportsTest.cpp`
- Purpose: covers two lazy mechanisms: local lazy call-through materialization and JITLink-backed lazy reexports.
- Important symbols: `dummyTarget`, `noReentry`, `DummyTargetMaterialized`, `NotifyResolvedCount`, `createLocalLazyCallThroughManager`, `createJITLinkLazyReexportsManager`, `lazyReexports`.
- Dependencies/config: host detection, `LLJIT`, `ObjectLinkingLayer`, `JITLinkRedirectableSymbolManager`, `absoluteSymbols`, `JITLinkReentryTrampolines`; skips if host/LCTM/memory access/RSMgr/LRMgr setup fails.
- Integration role: first test proves a trampoline triggers materialization exactly once and reaches the target; second proves lazy reexport installation affects lookup flags and can be removed via `ResourceTracker`.
- Risks: behavior depends on `ObjectLinkingLayer` being the active object layer and on an explicit `__orc_rt_reentry` absolute symbol; cleanup is mostly by tracker removal.
- Study notes: the second test never executes the lazy reexport, so it isolates symbol-table and resource-tracking behavior from runtime call-through behavior.
