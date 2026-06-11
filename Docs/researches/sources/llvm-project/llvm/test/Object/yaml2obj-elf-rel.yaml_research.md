# Research: sources/llvm-project/llvm/test/Object/yaml2obj-elf-rel.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/yaml2obj-elf-rel.yaml`
Purpose: broader REL and RELA construction test for big-endian MIPS ELF. Important visible config is `.rel.text` and `.rela.text` both targeting `.text`, mixed local/global symbols (`loc1`, `glob1`, `glob2`, `weak1`), and explicit addends in RELA; integration is `yaml2obj` to `llvm-readobj --sections -r`. Study note: section link/info defaults and symbol-table synthesis are part of what this test implicitly exercises.
