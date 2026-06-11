# Research: sources/llvm-project/llvm/test/DebugInfo/X86/invalid-cu-length-dwp.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/invalid-cu-length-dwp.s`
Purpose: warning regression for inconsistent package index sizes. The CU itself is valid, but `.debug_cu_index` records its `.debug_info.dwo` contribution length as one byte too short, and dwarfdump should warn instead of crashing. Dependency is package index/unit-size cross-validation. Risk: size mismatches are common in corrupted DWP files and can otherwise cause truncated reads.
