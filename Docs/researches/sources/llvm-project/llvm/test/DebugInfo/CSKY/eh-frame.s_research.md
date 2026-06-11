# Research: sources/llvm-project/llvm/test/DebugInfo/CSKY/eh-frame.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/CSKY/eh-frame.s`
Minimal CSKY `.eh_frame` content test. It checks CIE defaults such as return-address column 15 and CFA register R14, plus an FDE covering the tiny function; useful as a baseline for a relatively new backend’s unwind emission.
