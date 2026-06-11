# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-clmul.s

Source group: `group-007132-ac200c07026a`
Grouped report: `Docs/researches/groups/group-007132-ac200c07026a_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-clmul.s`
- Purpose: narrow regression for `pclmulqdq` on Sandy Bridge, covering register and memory-source forms only.
- Important configuration: same Sandy Bridge `llvm-mca`/`FileCheck` harness as the other files; expected output records `1` uOp for both forms, `14` vs `20` latency, `6.00` vs `5.67` throughput, and memory-form load usage.
- Dependencies and integration: relies on the Sandy Bridge scheduler model and the `pclmulqdq` instruction-table entry specifically; the resource section shows pressure split across `SBPort0`, `SBPort1`, and `SBPort5`, with memory form additionally using `SBPort23`.
- Risks: this file is effectively duplicated later as `resources-pclmul.s`, so duplicated maintenance can drift or create redundant failures. Because coverage is so small, it only catches table regressions for this single mnemonic, not interactions with wider SIMD families.
- Study notes: useful as a minimal reference when validating carry-less multiply modeling without the noise of the larger AVX file.
