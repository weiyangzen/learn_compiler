# Research: sources/llvm-project/llvm/lib/Target/X86/X86MacroFusion.cpp

Source group: `group-006627-47c5a71550c5`
Grouped report: `Docs/researches/groups/group-006627-47c5a71550c5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86MacroFusion.cpp`
- `Purpose:` X86-specific scheduling mutation predicate for macro-fusing compare/test-style instructions with conditional branches.
- `Important symbols/config:` `classifyFirst`, `classifySecond`, `shouldScheduleAdjacent`, `createX86MacroFusionDAGMutation`.
- `Dependencies:` `X86BaseInfo` fusion classifiers, `X86Subtarget` feature queries, generic `MacroFusion`/`ScheduleDAGMutation` infrastructure.
- `Integration role:` plugs X86 fusion rules into the machine scheduler via `createMacroFusionDAGMutation(..., BranchOnly=true)`.
- `Behavioral highlights:` fusion is disabled unless the subtarget exposes `hasBranchFusion()` or `hasMacroFusion()`. Branch-fusion mode permits only `CMP`/`TEST` before any fuseable conditional jump; macro-fusion mode defers to `X86::isMacroFused`.
- `Risks:` behavior is feature-bit sensitive; a mismatch between opcode classification helpers and real hardware behavior will perturb scheduling and benchmarking rather than correctness.
- `Study notes:` this file is intentionally thin; most policy lives in `X86BaseInfo` classification tables and subtarget feature definitions.
