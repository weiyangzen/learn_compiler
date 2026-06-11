# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/partial-reg-update-2.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/partial-reg-update-2.s`
Tests partial-register propagation through `imulq`, `lzcntw`, then a 32-bit `addl` consumer on `ebx`, showing the super-register user must wait on the partial 16-bit write. Key symbols are the mixed-width aliases `%bx/%ebx`; study note: this is a compact “16-bit write poisons 32-bit consumer” case.
