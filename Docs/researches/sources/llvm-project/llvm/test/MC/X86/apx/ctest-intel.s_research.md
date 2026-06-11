# Research: sources/llvm-project/llvm/test/MC/X86/apx/ctest-intel.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/ctest-intel.s`
- Purpose: Intel-syntax mirror of the `ctest*` matrix, covering the same condition codes, `{dfv=of}` attribute, aliases, immediate/register/memory combinations, and synonym spellings.
- Important details: It checks Intel-style size-annotated memory operands and destination/source ordering, plus alias printing for `{evex} test`. Integration role is parity for a very syntax-sensitive instruction family; study note is that this file is primarily about parser/pretty-printer stability because the encoding matrix already exists in the AT&T version.
