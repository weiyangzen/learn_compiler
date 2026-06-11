# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZLongBranch.cpp

Source group: `group-006594-f50b421fe310`
Grouped report: `Docs/researches/groups/group-006594-f50b421fe310_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZLongBranch.cpp`
Purpose: Late MachineFunction pass that ensures SystemZ branch instructions stay within architectural displacement limits by converting out-of-range branches to longer forms.

Important symbols/configuration:
- `SystemZLongBranch : MachineFunctionPass` with `getRequiredProperties().setNoVRegs()`: intended after register allocation.
- Range constants: `MaxBackwardRange = 0x10000`, `MaxForwardRange = 0xfffe`.
- State structs:
  - `MBBInfo`: block address, non-terminator size, alignment, terminator count.
  - `TerminatorInfo`: branch MI, assumed address/size, target block, extra relaxed size.
  - `BlockPosition`: running assumed address plus conservative alignment knowledge.
- Two-phase conservative algorithm:
  - `initMBBInfo`: addresses assuming no branch relaxation.
  - Early exit if all branches fit.
  - `setWorstCaseAddresses`: addresses assuming all relaxable branches use long form.
  - `relaxBranches`: single walk deciding branch-by-branch using final backward and worst-case forward addresses.
- Relaxation helpers:
  - Simple opcode swaps: `J -> JG`, `BRC -> BRCL`.
  - Structural splits: `BRCT/BRCTG` become decrement+`BRCL`; compare-and-branch families become compare+`BRCL`.

Dependencies/integration role:
- Uses `SystemZInstrInfo::getBranchInfo` and instruction sizing.
- Mutates MIR after layout is known enough to reason about byte ranges.
- Updates debug values for branch-on-count replacements via `substituteDebugValuesForInst`.

Risks:
- Address arithmetic is conservative by design; may over-relax relative to a fixed-point relaxation algorithm, trading code size for compile-time predictability.
- `MBBInfo::Size` and `NumTerminators` are never reset inside `initMBBInfo`; correctness relies on `MBBs.resize` value-initialization on fresh vectors each run.
- Assumes terminators are clustered at block end except debug instructions.
- Any new relaxable branch opcode must be added to both `describeTerminator` and `relaxBranch`.

Study notes:
- The key idea is “worst-case forward / exact-so-far backward” address reasoning to avoid quadratic relaxation.
- Good file to study for LLVM target-specific late layout repair passes.
