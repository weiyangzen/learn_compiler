# Research: sources/llvm-project/llvm/test/MC/Mips/msa/set-msa-directive-bad.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/set-msa-directive-bad.s`
- Purpose/coverage: verifies `.set nomsa` disables MSA instruction acceptance and `.set msa` re-enables it, with feature-gating errors on MSA ops when disabled.
- Notes: This is feature-state transition coverage rather than encoding coverage. It is useful for distinguishing command-line `-mattr=+msa` from local assembly-state toggles.
