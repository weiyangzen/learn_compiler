# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/build-attributes-melformed-type.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/build-attributes-melformed-type.s`
- Purpose/integration: malformed-type regression for extended build attributes parsing from YAML-built ELF input.
- Key/risk/study: the subtype “Type” byte is set to `9` instead of `0|1`, and the expected output includes partial `BuildAttributes { FormatVersion: 0x41 ... }` before the error; useful for studying how much structure the parser emits before hard failure.
