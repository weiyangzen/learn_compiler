# Research: sources/llvm-project/llvm/test/tools/llvm-ml/label_errors.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/label_errors.asm`
Purpose: ensures `{` and `}` are no longer accepted as label names. Important symbols/configuration: two one-line label forms with exact start-of-statement errors. Dependencies/integration: parser tokenization boundary case. Risks/study notes: comment says these used to be valid, so this is a compatibility break guard.
