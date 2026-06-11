# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/Hexagon/truncated-inst.yaml

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/Hexagon/truncated-inst.yaml`
Purpose: synthetic ELF with a one-byte `.data` section used to confirm `--disassemble-all` prints a truncated Hexagon instruction as `<unknown>`. Important config is YAML ELF generation via `yaml2obj`, machine `EM_HEXAGON`, and content `55`. Integration role is decoder failure handling on insufficient bytes; risk is low but format-sensitive.
