# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrInfo.cpp

Source group: `group-006587-dfc93624ce23`
Grouped report: `Docs/researches/groups/group-006587-dfc93624ce23_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrInfo.cpp`
- Purpose: machine-level instruction-info implementation for SPARC after instruction selection.
- Important symbols/configuration: stack-slot recognizers `isLoadFromStackSlot` / `isStoreToStackSlot`; branch helpers (`analyzeBranch`, `insertBranch`, `removeBranch`, `reverseBranchCondition`, `isBranchOffsetInRange`); `copyPhysReg` for integer/FP/ASR copies including subregister decomposition; stack spill/reload emitters; `getGlobalBaseReg()` using `GETPCX`; `getInstSizeInBytes()` with delay-slot-aware sizing; compare analysis/optimization; post-RA pseudo expansion for `LOAD_STACK_GUARD` and `V8BAR`.
- Dependencies: generated `SparcGenInstrInfo.inc`, `SparcMachineFunctionInfo`, `SparcSubtarget`, `SparcRegisterInfo`, branch opcodes and `SPCC` enums, MachineFunction/frame/memoperand infrastructure.
- Integration role: this file serves later codegen passes, register allocation, branch relaxation, spill code emission, pseudo expansion, and some peephole compare optimization.
- Risks: branch analysis only handles recognized SPARC terminator shapes; anything more complex falls back conservatively. Instruction sizing intentionally counts delay slots, which affects relaxation decisions. `optimizeCompareInstr()` is careful about live/use of `ICC`, but correctness depends on opcode coverage and exact branch/move condition forms.
- Study notes: pair this with `SparcInstrAliases.td` and `SparcInstrFormats.td` for branch families, and with `SparcISelLowering.cpp` for the `GETPCX`/global-base and stack-guard paths.
