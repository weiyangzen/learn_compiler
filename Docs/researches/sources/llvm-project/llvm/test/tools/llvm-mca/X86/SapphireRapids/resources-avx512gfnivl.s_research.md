# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512gfnivl.s

Source group: `group-007139-e8b4f24017e9`
Grouped report: `Docs/researches/groups/group-007139-e8b4f24017e9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512gfnivl.s`
- Purpose: VL companion to the previous file, covering XMM/YMM GFNI instruction-table behavior on Sapphire Rapids.
- Important symbols/configuration: tests the same three GFNI families across XMM/YMM register, memory, broadcast-memory, masked, and zero-masked forms under `llvm-mca -mcpu=sapphirerapids -instruction-tables`.
- Dependencies/integration: checks that VL GFNI instructions use the same logical model as ZMM forms but with better throughput (`0.50`) and dual-port execution split across `SPRPort00` and `SPRPort01`; memory forms add ports 2/3/10.
- Risks: the same visible duplication exists for `vgf2p8affineqb`, so masked-merge coverage again appears missing. The file is otherwise template-generated, so small source mistakes can fan out across many check rows.
- Study notes: compared with the ZMM file, throughput halves from `1.00` to `0.50` while latencies remain structurally similar; masked/zeroed variants mostly affect latency, not resource mix.
