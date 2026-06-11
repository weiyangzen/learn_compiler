# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-xsave.s

Source group: `group-007147-4bcda01237f9`
Grouped report: `Docs/researches/groups/group-007147-4bcda01237f9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-xsave.s`
- Purpose: small focused regression for XSAVE-family state instructions on Skylake client.
- Important configuration: `xgetbv`, `xrstor`, `xrstors`, `xsave`, `xsetbv` are run under `llvm-mca ... -mcpu=skylake -instruction-tables`. Checks capture that all are side-effecting (`U`), memory-touching except `xgetbv`, and comparatively heavy on ports/uOps, especially `xsave`.
- Dependencies/integration: exercises the specialized X86 scheduling entries for extended-state instructions and verifies their exposure through `llvm-mca` tables.
- Risks: low file complexity but high sensitivity to model tuning. These instructions are rare and privileged/OS-facing, so regressions may go unnoticed elsewhere; this file is the direct guardrail.
- Study notes: `xrstor` and `xrstors` are modeled identically here; `xsave` is heavier than restore; `xsetbv` is marked as load/store in the check output despite register syntax, so printer/model conventions matter when reading failures.
