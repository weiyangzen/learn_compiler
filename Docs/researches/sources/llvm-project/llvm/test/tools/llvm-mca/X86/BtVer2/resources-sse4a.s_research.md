# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-sse4a.s

Source group: `group-007101-ac6aca6d756c`
Grouped report: `Docs/researches/groups/group-007101-ac6aca6d756c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-sse4a.s`
- Purpose: covers AMD-specific SSE4a instructions `extrq`, `insertq`, `movntsd`, and `movntss`.
- Important configuration/symbols: `extrq` is 1 uOp and cheap; `insertq` is 1 uOp but throughput 2.00; non-temporal scalar stores are modeled as store-only with 3-cycle latency.
- Dependencies/integration: specifically validates BtVer2’s AMD extension support, using `JFPU*` plus `JVALU*` for bitfield insert/extract and `JSAGU/JSTC` for non-temporal stores.
- Risks/study notes: small file but architecturally important because SSE4a is AMD-only. Any accidental Intel-centric normalization in the assembler or scheduler would likely surface here first.
