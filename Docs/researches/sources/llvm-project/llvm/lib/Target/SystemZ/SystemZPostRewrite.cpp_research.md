# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZPostRewrite.cpp

Source group: `group-006595-0a904b268f08`
Grouped report: `Docs/researches/groups/group-006595-0a904b268f08_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZPostRewrite.cpp`

- Purpose: a post-register-allocation `MachineFunctionPass` that replaces remaining SystemZ pseudos before later passes like copy propagation can alter register relationships the pseudos rely on.
- Important symbols/configuration: `SystemZPostRewrite`, `selectMI`, `selectMBB`, `selectLOCRMux`, `selectSELRMux`, `expandCondMove`; statistics `MemFoldCopies` and `LOCRMuxJumps`; pass registration name `"systemz-post-rewrite"`.
- Dependencies: uses `SystemZInstrInfo` for opcode lookup/commuting, `SystemZ::getTargetMemOpcode`, `SystemZ::isHighReg`, `LivePhysRegs`, `MachineInstrBuilder`, CFG mutation APIs on `MachineBasicBlock`, and debug-value substitution via `substituteDebugValuesForInst`.
- Integration role: finalizes pseudo selection after physreg assignment, especially for memory-fold pseudos and mixed high/low 32-bit conditional move pseudos (`LOCRMux`, `SELRMux`). It may rewrite a pseudo either into a real opcode or into an explicit branch/copy CFG sequence.
- Risks: correctness depends on 32-bit high-vs-low register bank constraints. `expandCondMove` splits blocks, transfers successors, reconstructs live-ins, and inverts the branch mask with `CCMask ^ CCValid`; any mismatch here can create CFG/liveness/debug-info bugs. `selectSELRMux` also has a rare same-source-register fast path to avoid bad kill-flag behavior after machine CSE/CP.
- Study notes: the key design point is “late lowering because register allocation decides high vs low halves.” Read `selectSELRMux` carefully; it shows how the backend tries to salvage direct conditional-move opcodes by inserting copies before falling back to CFG expansion.
