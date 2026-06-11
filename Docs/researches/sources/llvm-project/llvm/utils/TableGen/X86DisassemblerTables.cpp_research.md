# Research: sources/llvm-project/llvm/utils/TableGen/X86DisassemblerTables.cpp

Source group: `group-007284-803a15dca8ef`
Grouped report: `Docs/researches/groups/group-007284-803a15dca8ef_research.md`

## `sources/llvm-project/llvm/utils/TableGen/X86DisassemblerTables.cpp`
Purpose: builds and emits the X86 hierarchical decode tables: attribute-mask-to-context mapping, opcode-to-ModRM decisions, and compacted ModRM lookup tables. Important symbols: `inheritsFrom`, `outranks`, `getDecisionType`, `DisassemblerTables::{emit, emitInstructionInfo, emitContextTable, emitContextDecision, setTableFields}`, and the stringifier helpers; deps include `X86DisassemblerShared.h`, `X86ModRMFilters.h`, decoder-common macros/enums, and LLVM formatting/output utilities. Integration/risk/study notes: this file encodes a large amount of X86 decode precedence and context inheritance by hand, detects primary decode conflicts, and compresses ModRM tables structurally; it is high-risk for maintenance because enum expansions/macros must stay aligned with decoder-common definitions, and subtle precedence bugs here directly affect runtime disassembly selection.
