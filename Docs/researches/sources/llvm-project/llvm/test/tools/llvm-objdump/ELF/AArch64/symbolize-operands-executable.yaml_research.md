# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/symbolize-operands-executable.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/symbolize-operands-executable.yaml`
- Purpose: Executable ELF fixture verifying operand symbolization in AArch64 disassembly with actual section addresses and optional `--adjust-vma`. It expects synthesized loop labels plus use of the global data symbol `symbol`.
- Dependencies/integration/risk/study notes: Important visible state is `_start` at `0x4000`, `symbol` at `0x500c`, and branch/ADR/ADRP instruction bytes. Study note: this complements the relocatable test by showing how symbolization behaves once addresses are fixed.
