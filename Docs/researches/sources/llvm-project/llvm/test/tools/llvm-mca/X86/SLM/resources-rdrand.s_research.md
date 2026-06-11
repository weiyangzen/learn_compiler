# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-rdrand.s

Source group: `group-007130-ebd0ba8761c6`
Grouped report: `Docs/researches/groups/group-007130-ebd0ba8761c6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-rdrand.s`
- Purpose: SLM regression for hardware random number generation (`rdrand`) across widths.
- Important configuration: three register destinations, no memory forms.
- Important symbols/data: all widths are side-effecting, single-uop instructions with fixed latency `100` and throughput `1.00`, all on `SLM_FPC_RSV0`.
- Dependencies: `llvm-mca` modeling of special microcoded/system instructions.
- Integration role: protects classification of `rdrand` as a long-latency special op, not a normal integer instruction.
- Risks/study notes: the constant `100` latency is clearly a stand-in model value, so consumers should treat it as “very slow/unpredictable” rather than a measured cycle count.
