# Research: sources/llvm-project/llvm/test/tools/llvm-ml/anonymous_labels_errors.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/anonymous_labels_errors.asm`
Purpose: negative test for `@B` before any `@@`. Important symbols/configuration: checks both a semantic error (`Expected @@ label before @B reference`) and a parser-side `Unexpected identifier!`; notes trailing `@F` is currently not rejected. Dependencies/integration: documents a known limitation requiring more than one pass. Risks/study notes: the embedded note is important context: unmatched forward anonymous refs are intentionally undervalidated today.
