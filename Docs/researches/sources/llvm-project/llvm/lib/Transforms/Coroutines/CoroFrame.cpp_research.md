# Research: sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroFrame.cpp

Source group: `group-006642-753262ed83ee`
Grouped report: `Docs/researches/groups/group-006642-753262ed83ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroFrame.cpp`
- Purpose: core coroutine-frame construction and spill/reload machinery. It discovers suspend-crossing values, lays out the frame, rewrites uses to frame accesses, and synthesizes coroutine-frame debug info.
- Important symbols: `FrameDataInfo`, `FrameTypeBuilder`, `buildFrameLayout`, `insertSpills`, `buildFrameDebugInfo`, `normalizeCoroutine`, `BaseABI::buildCoroutineFrame`, plus numerous helpers for PHI rewriting, swifterror elimination, lifetime sinking, and alias recreation.
- Layout logic: frame includes ABI-specific header fields, promise storage, suspend index, allocas, and spilled SSA values. `FrameTypeBuilder` supports optimized field packing and dynamic-alignment padding when frame alignment caps spill alignment.
- Dependencies: `StackLifetime`, `OptimizedStructLayout`, dominator tree, debug info APIs, materialization/spill utilities, suspend-crossing analysis, CFG utilities, mem2reg.
- Integration role: this is the structural heart of coroutine lowering. Later split and cleanup passes rely on `Shape.FramePtr`, `FrameSize`, `FrameAlign`, per-field offsets, and normalized CFG produced here.
- Risks: very assumption-dense. Examples: special handling for switch-ABI promise placement, manual PHI/EH CFG rewriting, heuristics around lifetime marker sinking, and debug-info salvage through load/store chains. Bugs here would likely surface as miscompiles rather than simple pass failures.
- Study notes: a few especially important subtopics to trace are `rewritePHIs` for suspend-crossing normalization, `insertSpills` for value remapping, and `buildFrameDebugInfo` for C++-only artificial `__coro_frame` exposure.
