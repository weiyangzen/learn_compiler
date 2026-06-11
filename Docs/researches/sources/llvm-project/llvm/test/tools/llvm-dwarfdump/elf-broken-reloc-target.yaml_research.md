# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/elf-broken-reloc-target.yaml

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/elf-broken-reloc-target.yaml`
Purpose: negative ELF parsing test for invalid relocation target section indices. Important bits: only a `.rela.debug_info` section with `Info: 0xFF`, plus an expected “failed to get relocated section” error. Dependencies/integration: `yaml2obj` produces the malformed reloc section, `llvm-dwarfdump` surfaces the low-level object-file error. Risks/study notes: tiny but very specific to ELF `sh_info` validation behavior.
