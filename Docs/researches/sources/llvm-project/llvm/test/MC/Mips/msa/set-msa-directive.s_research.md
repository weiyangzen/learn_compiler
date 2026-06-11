# Research: sources/llvm-project/llvm/test/MC/Mips/msa/set-msa-directive.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/set-msa-directive.s`
- Purpose/coverage: positive counterpart to the previous file, checking `.set msa` is re-emitted and allows several `addvi.*` and `subvi.*` instructions.
- Notes: Simple printer/state propagation test using `llvm-mc | FileCheck`. It confirms that local state, not just CLI feature flags, is preserved in assembly output.
