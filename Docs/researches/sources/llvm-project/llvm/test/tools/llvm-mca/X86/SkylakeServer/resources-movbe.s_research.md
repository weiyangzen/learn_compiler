# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-movbe.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-movbe.s`
- Purpose: tests byte-swap move instruction `movbe` for 16/32/64-bit load and store forms.
- Important symbols/config: stores are 3 uOps / 2-cycle latency; loads are 2 uOps / 6-cycle latency. Store forms consume store-data/store-address resources plus an extra execution port.
- Dependencies/integration: depends on correct selection of `movbe*` mnemonics and on modeling byte-swap work fused with memory access.
- Risks/study notes: useful contrast with plain loads/stores: `movbe` is not just a normal move with memory flags. Any change in endian-swap lowering could perturb these numbers.
