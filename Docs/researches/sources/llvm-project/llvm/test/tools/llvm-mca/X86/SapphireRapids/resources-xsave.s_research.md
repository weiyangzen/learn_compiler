# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-xsave.s

Source group: `group-007143-b4245c06f036`
Grouped report: `Docs/researches/groups/group-007143-b4245c06f036_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-xsave.s`

Purpose: a small targeted `llvm-mca` regression test for XSAVE/XRSTOR-family state-management instructions and XCR access instructions on Sapphire Rapids.

Important configuration/symbols:
- `RUN:` again fixes `x86_64` plus `-mcpu=sapphirerapids`.
- Covered ops are `xgetbv`, `xrstor`, `xrstors`, `xsave`, and `xsetbv`.
- Checks validate the same instruction-table columns and the final port-pressure mapping.

Dependencies/integration role:
- Depends on the Sapphire Rapids scheduler model for privileged/system state-management instructions.
- Complements the broader x86 and x87 files by isolating XSAVE-domain behavior, which has very different microarchitectural cost from ordinary ALU/FPU instructions.
- Useful as a narrow canary for changes in modeling of XCR access and architectural state save/restore.

Risks:
- Very small coverage: no addressing variants, no `xsavec/xsaveopt/xsaves`, and only one memory operand shape.
- These instructions are side-effecting and model-sensitive; minor backend changes can shift many checked numbers at once.
- `xrstor`/`xrstors` are checked as both load and store capable here, so any future refinement in side-effect classification will break the file.

Study notes:
- `xgetbv`/`xsetbv` are expensive register/system ops with no normal load/store footprint.
- `xrstor`/`xrstors` concentrate pressure on load-related ports, while `xsave` is the heaviest instruction in the file and spreads work across execution plus store resources.
- Because the sample is tiny, this file is best read as a scheduler sanity check, not exhaustive XSAVE coverage.
