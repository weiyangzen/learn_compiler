# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-xsave.s

Source group: `group-007098-c0768afe06f9`
Grouped report: `Docs/researches/groups/group-007098-c0768afe06f9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-xsave.s`
Purpose: focused Broadwell test for XSAVE-family and XCR access instructions.

Important configuration/symbols:
- `RUN: llvm-mca -mtriple=x86_64-unknown-unknown -mcpu=broadwell -instruction-tables`
- Covered ops: `xgetbv`, `xrstor`, `xrstors`, `xsave`, `xsetbv`.

Dependencies/integration:
- Depends on privileged/system-instruction modeling in LLVM MCA plus `FileCheck`.
- Complements the larger x86/x87 suites with explicit coverage for extended-state save/restore instructions relevant to ABI and OS context switching.

Risks:
- These are privileged/stateful instructions with coarse modeling; exact performance is likely approximate.
- Small model changes in save/restore machinery will affect multiple ABI-relevant tests.

Study notes:
- `xgetbv` is cheap (2 uOps), while `xrstor/xrstors/xsave` are large multi-uOp memory RMW operations.
- `xsave` is the heaviest entry here and uniquely adds stronger store-side pressure.
