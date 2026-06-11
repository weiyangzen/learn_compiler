# Research: sources/llvm-project/llvm/test/tools/llvm-ml/no_section_error.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/no_section_error.asm`
Purpose: verifies data directives outside any section are rejected. Important symbols/configuration: bare `BYTE 2, 3, 4` with expected section-context diagnostic. Dependencies/integration: same section-state machine as other context tests. Risks/study notes: complements `bare_proc_error.asm` for non-procedure directives.
