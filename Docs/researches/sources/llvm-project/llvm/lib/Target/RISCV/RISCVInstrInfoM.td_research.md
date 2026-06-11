# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoM.td

Source group: `group-006567-4a930e0c6982`
Grouped report: `Docs/researches/groups/group-006567-4a930e0c6982_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoM.td`

Defines integer multiply/divide support for `Zmmul` and `M`, including custom DAG nodes for operations whose RV64 W semantics need explicit tracking, concrete instructions, and selection patterns/optimizations.

Important symbols/configuration:
- Target DAG nodes: `riscv_mulhsu`, plus RV64 W-form nodes `riscv_divw`, `riscv_divuw`, `riscv_remuw`.
- Native instructions are split cleanly:
  - `Zmmul`: `MUL`, `MULH`, `MULHSU`, `MULHU`, and RV64 `MULW`.
  - `M`: `DIV`, `DIVU`, `REM`, `REMU`, and RV64 `DIVW`, `DIVUW`, `REMW`, `REMUW`.
- All RV64 W-forms are marked `IsSignExtendingOpW = 1`, matching backend assumptions used elsewhere.

Dependencies/integration:
- Reuses base templates `ALU_rr`, `ALUW_rr`, pattern helpers `PatGprGpr`, and RV64-only helper fragments from `RISCVInstrInfo.td` such as `binop_allwusers`, `assertzexti32`, and `sexti32`.
- Integrates with generic selection by mapping standard SDNodes (`mul`, `sdiv`, `udiv`, `srem`, `urem`) where possible, and target-specific nodes where W-form semantics matter.

Risks:
- The custom RV64 W DAG nodes exist because generic matching is insufficient for defined/undefined behavior and sign-extension tracking; simplifying them away would risk wrong-code.
- Some patterns intentionally select full-width `DIVU`/`REMU` instead of `DIVUW`/`REMUW` when the surrounding mask proves equivalence; this is correct but non-obvious.
- The final RV64 `MULHU` pattern is a specialized optimization for zero-ext 32x32 multiply without `Zba`; it is easy to miss when debugging unexpected codegen.

Study notes:
- This file is compact but semantically dense: most complexity is in the pattern section, not the opcode declarations.
- The division/remainder W-form handling is the main thing to study if investigating RV64 legality/sign-extension issues.
- `HasStdExtZmmul` vs `HasStdExtM` is an important split: multiplication can exist without division.
