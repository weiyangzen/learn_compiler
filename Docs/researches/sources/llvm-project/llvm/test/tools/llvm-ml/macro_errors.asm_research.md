# Research: sources/llvm-project/llvm/test/tools/llvm-ml/macro_errors.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/macro_errors.asm`
Purpose: negative parser/semantic tests for macro definitions. Important symbols/configuration: vararg-not-last, colliding parameter names, missing qualifier after `param:`, stray `ENDM`, and missing terminating `endm`. Dependencies/integration: macro-definition validator and parser recovery. Risks/study notes: recovery behavior is part of the test because one bad macro leads to a following `unexpected 'ENDM'` diagnostic.
