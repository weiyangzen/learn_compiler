# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/X86/invalid_cu_header_length.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/invalid_cu_header_length.s`
Purpose: negative parse test for a CU whose declared length exceeds the available `.debug_info.dwo` bytes. Important bits: just `.long 16` and `.short 5`, expecting “compile unit exceeds .debug_info section range”. Dependencies/integration: targets early CU header bounds checking in `llvm-dwp`. Risks/study notes: tiny repro; great for locating header-length checks.
