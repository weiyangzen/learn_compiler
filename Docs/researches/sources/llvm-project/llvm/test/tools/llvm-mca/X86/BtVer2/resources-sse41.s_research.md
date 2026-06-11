# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-sse41.s

Source group: `group-007101-ac6aca6d756c`
Grouped report: `Docs/researches/groups/group-007101-ac6aca6d756c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-sse41.s`
- Purpose: BtVer2 regression for SSE4.1 blends, dot products, inserts/extracts, widening/narrowing moves, min/max extensions, rounding, `ptest`, and `movntdqa`.
- Important configuration/symbols: variable-blend ops (`blendv*`, `pblendvb`) expand to 3 uOps; dot products (`dppd`, `dpps`) are among the heaviest here; `pmulld` is more expensive than `pmuldq`; extract/store forms are explicitly separated.
- Dependencies/integration: exercises many distinct vector datapaths plus AGUs for load/store forms. This file is a good boundary test for newer SSE4.1 instructions mapped onto an older AMD core model.
- Risks/study notes: widening move family (`pmovsx*`, `pmovzx*`) is modeled uniformly and cheaply; that regularity is useful but brittle if backend per-width costs become more precise. Dot-product and variable-blend modeling are the most likely to change and cause large diff churn.
