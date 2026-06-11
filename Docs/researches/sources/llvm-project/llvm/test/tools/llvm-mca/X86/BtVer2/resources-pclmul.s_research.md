# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-pclmul.s

Source group: `group-007101-ac6aca6d756c`
Grouped report: `Docs/researches/groups/group-007101-ac6aca6d756c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-pclmul.s`
- Purpose: checks BtVer2 scheduling for `pclmulqdq` register and memory forms.
- Important configuration/symbols: immediate selector `$11`; 1 uOp in both forms, latency 2 for register source and 7 with memory source.
- Dependencies/integration: depends on the BtVer2 model assigning work to `JFPU0` and `JVIMUL`, with memory form additionally consuming `JLAGU`.
- Risks/study notes: narrow but important ABI/tooling coverage because `pclmulqdq` is often performance-sensitive in crypto code. If the target model changes multiplier routing, this test will fail in a very localized way.
