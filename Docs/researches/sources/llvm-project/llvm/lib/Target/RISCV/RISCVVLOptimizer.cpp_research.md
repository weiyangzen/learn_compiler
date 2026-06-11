# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVVLOptimizer.cpp

Source group: `group-006577-9136de7d76be`
Grouped report: `Docs/researches/groups/group-006577-9136de7d76be_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVVLOptimizer.cpp`
Purpose: MachineFunction pass that reduces per-instruction RVV `VL` operands before `vsetvli` insertion, using sparse backward dataflow over demanded vector length.

Important symbols/configuration:
- Pass name/debug: `riscv-vl-optimizer`.
- `DemandedVL`: wrapper around `MachineOperand` with lattice-like `max()` and `vlmax()` sentinel handling.
- `OperandInfo`: models operand `EMUL` and `EEW`; compatibility check ensures producer/user lane-layout agreement.
- Main pass state: `DemandedVLs`, `Worklist`, `MRI`, `MDT`, `TII`.
- Core methods:
  - `isSupportedInstr`: excludes ops whose semantics depend on lanes past VL, stores, unsupported pseudos, some scalar-insert forms.
  - `isCandidate`: ensures a safe single-def, no live implicit defs, no FP exceptions, no volatile MMOs.
  - `checkUsers`: recursively peeks through `COPY`, PHI, tuple `INSERT_SUBREG`, verifying compatible EEW/EMUL all the way to real users.
  - `getMinimumVLForUser`: computes tighter demanded VL from a use, including special-case `vslidedown.vx` patterns from extractelement lowering.
  - `transfer`: propagates demanded VL backward to vector-producing defs.
  - `tryReduceVL`: rewrites instruction VL operand if a dominating smaller/common VL is available, optionally moving the MI to satisfy dominance.

Dependencies:
- Deeply tied to RVV pseudo metadata: `RISCVVPseudosTable`, `RISCVII` TSFlags helpers, `RISCVInstrInfo`, `RISCVRegisterInfo`.
- Requires `MachineDominatorTree`; assumes RVV pseudos still carry SEW/VL operands.
- Uses detailed opcode tables to derive operand EEW semantics.

Integration role:
- Runs in the MI pipeline before `RISCVInsertVSETVLI`.
- Shrinking VL can reduce later `vsetvli` pressure and enable smaller active vector lengths without changing elementwise semantics.

Risks:
- Opcode/operand EEW table is extensive and manual; missing/new pseudos degrade optimization or force conservative bailouts.
- Dominance-sensitive rewrite logic is subtle; correctness depends on safe motion checks and special handling for fault-only-first loads.
- `checkUsers` intentionally aborts on cases it cannot model; coverage gaps directly limit optimization reach.
- Tuple/segmented-store handling is specialized and fragile if tuple lowering changes.

Study notes:
- The pass is fundamentally a backward demanded-lanes analysis over MI SSA, not a general value-range pass.
- Read `getOperandLog2EEW` first; most of the pass’s correctness hinges on that EEW/EMUL reasoning.
