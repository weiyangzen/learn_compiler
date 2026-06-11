# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/note-gnu-property.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/note-gnu-property.s`
- Purpose/integration: broad x86 GNU property note decoder test covering valid property types, alignment behavior, feature/ISA bitsets, application-specific unknowns, and several corrupted encodings.
- Key/risk/study: key property types are stack size, no-copy-on-protected, `GNU_PROPERTY_X86_FEATURE_1_AND`, feature-needed/used, and ISA-needed/used; the broken tail cases are especially valuable because they specify the exact human-readable corruption wording the tools must preserve.
