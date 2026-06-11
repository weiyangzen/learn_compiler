# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVScheduleXSf.td

Source group: `group-006576-f8f565473046`
Grouped report: `Docs/researches/groups/group-006576-f8f565473046_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVScheduleXSf.td`
Purpose: schedule symbol definitions for SiFive vendor vector-style extensions under the `XSf` namespace, plus unsupported fallbacks.

Important symbols/configuration: `LMULSchedWritesVCIX` and `LMULWriteResVCIX` generate schedule families for multiple VC operand-shape suffixes (`I`, `X`, `IV`, `VV`, `FPR32V`, etc.). The file also defines special-case families with restricted LMUL domains like `WriteSF_VFNRClipV`, `WriteSF_VQMACC_DOD`, `WriteSF_VQMACC_QOQ`, `WriteSF_VFWMACC_QQQ`, `WriteSF_VFExp`, and `WriteSF_VFExpa`, alongside corresponding read symbols.

Dependencies: built entirely on the `LMUL*`/`LMULSEW*` machinery from `RISCVScheduleV.td`; included by `RISCVSchedule.td`. `UnsupportedSchedXsf` in the parent file composes the unsupported multiclasses declared here.

Integration role: extends the generic vector scheduling namespace with vendor-specific op families while preserving the same LMUL-aware naming and fallback patterns as standard RVV scheduling.

Risks: many names are generated programmatically; backend instruction defs must match exact suffix spelling. Some families use narrower LMUL lists than the generic defaults, so future instruction additions must preserve those legality constraints. Unsupported multiclasses only create empty schedule mappings, not semantic gating.

Study notes: this file is short but is a good example of how vendor extensions piggyback on the RVV schedule meta-framework instead of introducing a separate scheduling scheme.
