# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cmphs-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmphs-diagnostics.s`
Diagnostic test for `cmphs` (unsigned-higher-or-same). It validates restricted predicates, `/z` predication, width matching, immediate range `[0,127]`, and movprfx incompatibility, ensuring the MC layer rejects structurally valid-looking but semantically illegal forms.
