# Research: sources/llvm-project/llvm/lib/Target/X86/GISel/X86LegalizerInfo.h

Source group: `group-006611-57bdedbb4b24`
Grouped report: `Docs/researches/groups/group-006611-57bdedbb4b24_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/GISel/X86LegalizerInfo.h`
- Purpose: declares the X86 GlobalISel legalizer interface, i.e. target-specific legalization rules/hooks layered on `LegalizerInfo`.
- Important symbols: `X86LegalizerInfo`, stored `const X86Subtarget &Subtarget`, constructor taking `X86Subtarget` and `X86TargetMachine`, overrides `legalizeCustom` and `legalizeIntrinsic`.
- Custom legalization surface visible here: helpers for `G_BUILD_VECTOR`, integer/FP conversion opcodes, narrowing stores, rounding-mode ops, and `GLOBAL_VALUE`; this indicates X86 needs hand-written legalization for several nontrivial generic ops.
- Dependencies/integration: depends on GlobalISel legalization APIs and subtarget feature queries; the retained `Subtarget` reference is the key mechanism for per-CPU/per-mode legalization decisions.
- Risks/study notes: the file is declaration-only, so legality policy and exact opcode rewrites are elsewhere; the comment explicitly says this should eventually be TableGen-generated, so handwritten coverage may lag new generic opcodes.
