# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/simple-test.s

Source group: `group-007102-110bd352ae29`
Grouped report: `Docs/researches/groups/group-007102-110bd352ae29_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/simple-test.s`
- Purpose: smoke test for a supported instruction on BtVer2, plus confirmation that all `-skip-unsupported-instructions=*` modes leave supported-only input unchanged.
- Important configuration: four RUN lines share the same single instruction `add %edi, %eax`; checks 100-iteration steady-state metrics and resource pressure.
- Dependencies and integration: validates the basic `llvm-mca` execution path for BtVer2 and guards the CLI behavior of skip modes when no unsupported instruction is present.
- Risks: low semantic risk, but it still depends on exact numeric output and resource split (`0.50/0.50` across `JALU0/JALU1`).
- Study notes: this is the canonical “known-good supported instruction” fixture reused conceptually by the unsupported-instruction tests.
