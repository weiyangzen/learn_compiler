# Research: sources/llvm-project/llvm/test/tools/yaml2obj/COFF/basic-mips.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/basic-mips.yaml`
Purpose: basic COFF MIPS object generation with relocation round-trip. Important symbols/config: `.text` with `IMAGE_REL_MIPS_JMPADDR` relocation against external symbol `main`; header machine `IMAGE_FILE_MACHINE_R4000`. Integration role: architecture-specific relocation encoding coverage. Risk/study note: test is small but format-specific; relocation type names are the core contract.
