# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-pclmul.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-pclmul.s`
Minimal coverage for `pclmulqdq` with register and memory sources. Important expectations are 1 uOp / 6-cycle latency for the register form, and an added load uOp with 12-cycle latency for memory. Integration role is to pin down the carry-less multiply execution resource, which is distinct from ordinary integer multiply and ordinary SIMD ALU. Risk is low file complexity but high architectural specificity.
