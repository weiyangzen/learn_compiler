# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/partial-reg-update-4.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/partial-reg-update-4.s`
Purpose: combines real multiply latency with a partial-register hazard: `imulw %ax,%bx`, `lzcntw %ax,%bx`, `addw %cx,%bx`. The checks show `lzcntw` cannot overlap with `imulw`, yielding poor IPC and explicit `PdMul` plus EX-pipe pressure. Integration role is hazard-plus-latency interaction coverage; study note: this is stricter than `partial-reg-update-5.s` because a real producer precedes the stall.
