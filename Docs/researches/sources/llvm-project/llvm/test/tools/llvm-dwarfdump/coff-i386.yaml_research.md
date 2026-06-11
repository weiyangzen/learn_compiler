# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/coff-i386.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/coff-i386.yaml`
Purpose: i386 variant of the COFF DWARF smoke test. Key configuration is `IMAGE_FILE_MACHINE_I386`, `IMAGE_REL_I386_SECREL`, and explicit local symbols like `.Lsection_abbrev/.Lsection_info`; integration is dwarfdump’s 32-bit COFF relocation resolution, and the main risk is differing symbol naming and relocation width from the 64-bit cases.
