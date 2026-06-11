# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-sse42.s

Source group: `group-007101-ac6aca6d756c`
Grouped report: `Docs/researches/groups/group-007101-ac6aca6d756c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-sse42.s`
- Purpose: checks BtVer2 scheduling for CRC32 forms, SSE4.2 packed-string compare instructions, and `pcmpgtq`.
- Important configuration/symbols: CRC32 variants are all 3 uOps, throughput 2.00; `pcmpestr*`/`pcmpistr*` are much heavier, with 3 or 9 uOps and significant resource spread; `pcmpgtq` is cheap and MMX/SSE-style.
- Dependencies/integration: depends on complex backend modeling for string-compare instructions, including wide usage of `JVALU*`, `JFPU*`, AGUs, and store-side resources in the resource tables.
- Risks/study notes: this file is valuable because SSE4.2 string ops are easy to mis-model and much heavier than their syntax suggests. The contrast between `pcmpestr*` and `pcmpistr*` is a useful study point for explicit-length vs implicit-length forms.
