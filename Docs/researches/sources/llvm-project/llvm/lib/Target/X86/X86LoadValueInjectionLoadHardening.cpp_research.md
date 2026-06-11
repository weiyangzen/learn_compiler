# Research: sources/llvm-project/llvm/lib/Target/X86/X86LoadValueInjectionLoadHardening.cpp

Source group: `group-006626-3189ce9d0005`
Grouped report: `Docs/researches/groups/group-006626-3189ce9d0005_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86LoadValueInjectionLoadHardening.cpp`

- Purpose: machine pass implementing LVI load hardening. It models “gadgets” from load-like sources to leak/branch sinks, then inserts `LFENCE` so every CFG path from each source to each sink is cut by at least one fence.
- Important symbols: `MachineGadgetGraph` extends `ImmutableGraph<MachineInstr *, int>` and distinguishes CFG edges from gadget edges with `GadgetEdgeSentinel = -1`; `ArgNodeSentinel = nullptr` represents function arguments as gadget sources. Main logic lives in `X86LoadValueInjectionLoadHardeningImpl::{getGadgetGraph, trimMitigatedEdges, hardenLoadsWithHeuristic, hardenLoadsWithPlugin, insertFences}`.
- Configuration: hidden flags control plugin optimization (`x86-lvi-load-opt-plugin`), whether conditional branches count as sinks (`-no-cbranch`), and DOT emission/debug-only modes. If a plugin is supplied, the pass loads `optimize_cut` from a shared library and passes the graph as raw node/edge arrays.
- Dependencies: RDF (`DataFlowGraph`, `Liveness`) is used to walk def-use chains; `MachineLoopInfo`, `MachineDominatorTree`, and `MachineDominanceFrontier` support graph construction; `DynamicLibrary` is used for the external cut optimizer.
- Integration role: runs only when `X86Subtarget::useLVILoadHardening()` is enabled, and only on 64-bit targets. It supports both legacy and new PM, preserves CFG shape, and treats existing `LFENCE`s and, under control-flow-integrity mode, calls as mitigation barriers.
- Risks: the heuristic is intentionally approximate, not minimal. Sink detection is conservative but still local: `instrUsesRegToAccessMemory()` only inspects base/index address operands, and `instrUsesRegToBranch()` only checks direct register equality on conditional branches. The file also visibly contains a suspicious traversal check using `Def.Addr->getAttrs() & NodeAttrs::Dead` while iterating child defs, which is worth validating against intended dead-def filtering.
- Study notes: the pass repeatedly trims already-mitigated gadget edges before cutting more CFG edges. DOT output colors args blue, `LFENCE`s green, and gadget edges red/dashed, which makes the graph format useful for testing and audit.
