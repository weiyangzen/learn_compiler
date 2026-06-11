# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-lea.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-lea.s`
This file systematically enumerates `lea` addressing shapes over operand size, base/index width, scale, and displacement classes (`0`, `-16`, `1024`). The important result is that every enumerated form is modeled identically on Skylake: 1 uOp, 1-cycle latency, 0.50 throughput, consuming ports 1 and 5 evenly. Integration role is to prevent accidental complexity distinctions among LEA encodings in the scheduler model. Study note: the file is intentionally exhaustive to catch tablegen/addressing regressions; risk is low semantic ambiguity but high output volume.
