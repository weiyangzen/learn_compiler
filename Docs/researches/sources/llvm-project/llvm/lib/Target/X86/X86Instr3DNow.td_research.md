# Research: sources/llvm-project/llvm/lib/Target/X86/X86Instr3DNow.td

Source group: `group-006620-f60f99d7e7ae`
Grouped report: `Docs/researches/groups/group-006620-f60f99d7e7ae_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86Instr3DNow.td`
- Purpose: TableGen description of legacy 3DNow!/3DNowA instructions, including binary ops, conversions, `FEMMS`, and prefetch-family instructions.
- Important symbols:
  - `I3DNow`, `I3DNow_binop`, `I3DNow_conv`: thin wrappers over generic `I` definitions with 3DNow-specific asm forms and register conventions.
  - `I3DNow_binop_rm`, `I3DNow_conv_rm`: generate register-register and register-memory forms with scheduling and load-folding metadata.
  - Instruction families such as `PAVGUSB`, `PFADD`, `PFMUL`, `PFRCP`, `PFRSQRT`, `PMULHRW`, plus 3DNowA-only `PF2IW`, `PI2FW`, `PFNACC`, `PFPNACC`, `PSWAPD`.
  - `FEMMS`, `PREFETCH`, `PREFETCHW`, `PREFETCHWT1` are defined explicitly rather than through the multiclasses.
- Dependencies: generic X86 TableGen bases like `I`, `Format`, `Pseudo`-style scheduling metadata, register class `VR64`, memory operand types, scheduling writes such as `WriteFAdd`, `WriteCvtPS2I`, `SchedWriteVecALU.MMX`, and predicates/features like `ThreeDNow`, `TB`, `HasPrefetchW`.
- Integration role: drives assembler syntax, encoder metadata, scheduler info, and pattern emission for these ISA extensions. Most defs have empty pattern lists, so instruction selection likely relies on other lowering paths or explicit intrinsics.
- Risks:
  - Mostly legacy ISA surface; maintenance risk is mismatched scheduling/feature gating rather than algorithmic logic.
  - `PREFETCHW` is explicitly noted as not actually 3DNow-specific, so this file mixes one cross-feature instruction into a legacy block.
  - Empty `pat` lists on most instructions mean semantics are not locally obvious from this file alone.
- Study notes:
  - `"$src1 = $dst"` constraints define destructive two-address forms.
  - The `rm` variants encode folded loads via `sched.Folded` and `sched.ReadAfterFold`.
  - This file is best read as declarative encoding/scheduling scaffolding, not semantic implementation.
