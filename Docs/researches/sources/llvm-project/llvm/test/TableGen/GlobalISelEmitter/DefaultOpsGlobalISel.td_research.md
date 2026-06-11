# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/DefaultOpsGlobalISel.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/DefaultOpsGlobalISel.td`
Purpose: tests `OperandWithDefaultOps` combined with GI complex operand matchers/renderers, including omitted defaults, explicit overrides, swapped operand order, nested non-root instructions, and repeated reuse. Important symbols are `omod`, `clamp`, `src_mods`, `gi_Select*` matchers, and instructions like `FFOO`, `FLOMP`, `FLAMP`, `FEEPLE`, `FMAX`; risks are wrong default insertion order, default leakage into non-default contexts, and bad renderer-to-suboperand indexing.
