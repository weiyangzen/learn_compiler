# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-rdrand.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-rdrand.s`
Verifies `rdrand` in 16/32/64-bit forms. The key result is the intentionally expensive system-style model: 1 uOp, 100-cycle latency, 0.25 throughput, flagged with side effects, and balanced port 0/1/5/6 usage. Integration role is to keep hardware RNG instructions out of normal ALU modeling. Risk is that these values are abstraction-oriented and may change if LLVM adjusts how non-deterministic instructions are represented.
