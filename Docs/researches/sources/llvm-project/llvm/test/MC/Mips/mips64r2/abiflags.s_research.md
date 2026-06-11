# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r2/abiflags.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r2/abiflags.s`
Purpose: checks `.MIPS.abiflags` emission for `mips64r2`.
Important symbols/configuration: same structure as base test, but section data begins `00004002`, encoding ISA revision 2.
Dependencies/integration: object metadata generation for ISA revision upgrades.
Risks: exact byte checks must change if ABI-flags schema or default flags change.
Study notes: compare only the revision nibble/word against sibling `abiflags.s` tests.
