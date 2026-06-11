# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512bitalgvl.s

Source group: `group-007106-b750fc77fd19`
Grouped report: `Docs/researches/groups/group-007106-b750fc77fd19_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512bitalgvl.s`
Purpose: VL companion to the BITALG test above, validating XMM/YMM encodings for the generic X86 `llvm-mca` tables.

Important symbols/configuration: it covers `vpopcntb`, `vpopcntw`, and `vpshufbitqmb` over XMM and YMM widths, with register/memory and masked/zero-masked variants. The checks show width-sensitive memory latency for `vpopcnt*` (`7` cycles for XMM loads, `8` for YMM loads) while register forms stay `1` uOp / `1` latency / `0.50` throughput. `vpshufbitqmb` remains `1` uOp / `5` latency for register operands, with memory latency `11` for XMM and `12` for YMM.

Dependencies/integration role: same harness as the full-width BITALG file, but specifically guards VL scheduling entries and memory-width effects. It helps keep XMM/YMM modeling aligned with the ZMM case without assuming identical latencies.

Risks: the file has repetitive masked/unmasked coverage, so a single formatter, parser, or aliasing change can trigger many failures. Since only the visible generic model is tested, any microarchitecture-specific divergence is out of scope here.

Study notes: this file is good for spotting width-scaling behavior in the generic model: register timings stay flat, while load latency increases with vector width.
