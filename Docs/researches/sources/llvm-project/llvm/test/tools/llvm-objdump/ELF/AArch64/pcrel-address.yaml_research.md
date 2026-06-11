# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/pcrel-address.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/pcrel-address.yaml`
- Purpose: ELF executable fixture checking how objdump prints AArch64 PC-relative `adr` and `adrp` targets against both symbol and plain address contexts. The `.text` bytes are hand-authored; `_start` is the only symbol.
- Dependencies/integration/risk/study notes: The key relationship is `.text` at `0x200100` versus `.data` at `0x220000`, producing absolute and intra-function target renderings. This is a compact study case for PC-relative pretty-print rules.
