# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/register-files-2.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/register-files-2.s`
Purpose: repeats the previous test with `-register-file-size=5` to force register allocation pressure. The key change is 26 RAT stall cycles and max FPU mappings capped at 5, while total created mappings stays 10. Integration role is direct PRF-size throttling regression; risk is tight coupling to rename-allocation policy and stall accounting.
