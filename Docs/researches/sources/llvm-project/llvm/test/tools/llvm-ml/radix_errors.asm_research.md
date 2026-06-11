# Research: sources/llvm-project/llvm/test/tools/llvm-ml/radix_errors.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/radix_errors.asm`
Purpose: negative tests for invalid digits under various radix/suffix combinations. Important symbols/configuration: invalid binary/octal/base-11/base-13/decimal cases and `.radix 9` rejecting digit `9`. Dependencies/integration: number parser diagnostics. Risks/study notes: complements `radix.asm` by pinning error categorization, not just acceptance.
