# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/instruction-info-view.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/instruction-info-view.s`
Purpose: verifies CLI/report gating for the “Instruction Info” section. Important configuration is the four RUN lines toggling `-instruction-info=true/false` and default behavior, with `DISABLED-NOT` and `ENABLED` prefixes checking output presence and formatting. Integration is report-surface regression testing rather than microarchitectural modeling; risk is pure output-format brittleness.
