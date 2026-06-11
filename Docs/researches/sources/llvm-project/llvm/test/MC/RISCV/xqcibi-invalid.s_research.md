# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcibi-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcibi-invalid.s`
Negative MC test for Qualcomm `Xqcibi` branch-immediate instructions. It exercises operand-count failures, forbidden `x0` GPR use, signed/unsigned immediate range checks, branch-offset alignment/range checks, and extension-gating differences between `-mattr=+xqcibi` and `-mattr=-xqcibi`. Dependency surface is `llvm-mc` + `FileCheck`; integration role is parser/validator diagnostics coverage for both normal and `qc.e.*` encodings. Risk: these checks are highly column-sensitive, so diagnostic wording/operand-position changes will break the test; study note: signed immediate classes split into small (`[-16,15]`/`[1,31]`) and extended (`[-32768,32767]`/`[1,65535]`) forms.
