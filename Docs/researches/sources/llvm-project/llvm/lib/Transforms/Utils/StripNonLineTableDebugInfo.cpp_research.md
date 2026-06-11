# Research: sources/llvm-project/llvm/lib/Transforms/Utils/StripNonLineTableDebugInfo.cpp

Source group: `group-006697-06dfe08f4139`
Grouped report: `Docs/researches/groups/group-006697-06dfe08f4139_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/StripNonLineTableDebugInfo.cpp`
Purpose: pass wrapper that strips debug info except line-table information.

Important symbols/configuration:
- `StripNonLineTableDebugInfoPass::run(Module&, ModuleAnalysisManager&)` calls `llvm::stripNonLineTableDebugInfo(M)` and preserves `CFGAnalyses`.

Dependencies:
- `llvm/IR/DebugInfo.h` for the underlying strip helper.

Integration role:
- Thin new-PM adapter around an existing module-level debug-info utility.

Risks:
- No local policy here; behavior is entirely delegated to the helper.
- Return value does not differentiate “changed” vs “unchanged”; it always preserves CFG analyses after calling the helper.

Study notes:
- This file is mostly pass wiring, not the stripping implementation itself.
