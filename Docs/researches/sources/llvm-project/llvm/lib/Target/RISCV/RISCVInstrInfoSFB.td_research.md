# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoSFB.td

Source group: `group-006568-fc029d59e0d8`
Grouped report: `Docs/researches/groups/group-006568-fc029d59e0d8_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoSFB.td`
This file defines pseudo-instructions for Short Forward Branch (SFB) based conditional execution/select patterns. It is not defining real ISA encodings; it is defining SelectionDAG-visible pseudos that later expand into branches plus dataflow-preserving instruction sequences.

Important symbols/configuration:
- Custom operand types: `bcc_opcode` carries a branch opcode as an operand; `sfb_rhs` is a `GPR` operand with a distinct `OPERAND_SFB_RHS` tag.
- `SDNodeXForm`s `CCtoRISCVBCC`, `CCtoQC_E_BccI`, `CCtoQC_BccI`, and `RISCVCCtoRISCVBCC` convert generic condition codes into encoded branch-selection operands, generally after inverting the condition.
- Core select pseudo: `PseudoCCMOVGPR` models “return falsev unless condition is true, then move truev”. A separate `PseudoCCMOVGPRNoX0` exists for conditional-move-fusion cases that rely on `c.mv` encoding restrictions.
- Reusable pseudo classes: `SFBALU_rr`, `SFBALU_ri`, `SFBLUI`, `SFBLoad`, `SFBShift_ri`, `SFBShiftW_ri` are templates for conditional ALU/load/shift forms used by `optimizeSelect`.
- Capability is segmented by predicates: `HasShortForwardBranchIALU`, `HasShortForwardBranchIMinMax`, `HasShortForwardBranchIMul`, `HasShortForwardBranchILoad`, and `HasConditionalMoveFusion`.

Dependencies/integration role:
- Depends on `RISCVCC` helpers, SelectionDAG condition codes, and later pseudo expansion in `RISCVExpandPseudoInsts` and size accounting in `getInstSizeInBytes` as noted in comments.
- Bridges mid-level select patterns (`riscv_selectcc`, `abs`) to branch-based instruction sequences without exposing those mechanics in earlier compiler stages.
- Scheduling resources (`WriteSFB`, `ReadSFBALU`, `ReadSFBJmp`) let the scheduler reason about pseudos before expansion.

Risks:
- The condition inversion logic is subtle and central; getting the wrong inverse or wrong select opcode class would silently miscompile.
- Size comments show that code size accounting is external; pseudo definition changes require corresponding updates elsewhere.
- Constraint usage (`$dst = $falsev`) is semantically important because the “false” value is the default path and expansion relies on that tied register behavior.
- Load/minmax/mul coverage is feature-fragmented; support gaps are intentional but easy to overlook in pattern debugging.

Study notes:
- Read this file as a lowering strategy for `select` and branchless idioms, not as ISA content.
- The most useful path is: pattern -> pseudo operand encoding (`bcc_opcode`) -> later expansion contract described in comments.
