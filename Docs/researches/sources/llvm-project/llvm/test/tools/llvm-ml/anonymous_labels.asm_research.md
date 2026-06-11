# Research: sources/llvm-project/llvm/test/tools/llvm-ml/anonymous_labels.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/anonymous_labels.asm`
Purpose: tests MASM anonymous labels `@@`, forward refs `@F`, and backward refs `@B`. Important symbols/configuration: verifies multiple forward jumps coalesce to the same generated temporary label and backward jumps bind to the nearest prior `@@`. Dependencies/integration: exercises label resolution and temporary-symbol generation in emitted assembly. Risks/study notes: proves resolution order across multiple anonymous labels, which is easy to regress in a single-pass parser.
