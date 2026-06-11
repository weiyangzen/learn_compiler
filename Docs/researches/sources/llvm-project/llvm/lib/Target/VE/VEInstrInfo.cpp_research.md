# Research: sources/llvm-project/llvm/lib/Target/VE/VEInstrInfo.cpp

Source group: `group-006600-51f3a0cb113d`
Grouped report: `Docs/researches/groups/group-006600-51f3a0cb113d_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEInstrInfo.cpp`

Implements VE’s `TargetInstrInfo` behavior that cannot be expressed in TableGen alone: branch analysis/editing, physical register copies, stack-slot spill/reload helpers, immediate folding, global-base setup, and post-RA pseudo expansion.

- Important symbols:
  - `IsIntegerCC`, `GetOppositeBranchCondition`: classify/invert `VECC::CondCode`; branch reversal depends on the enum layout staying coherent with TableGen condition codes.
  - `isUncondBranchOpcode`, `isCondBranchOpcode`, `isIndirectBranchOpcode`, `parseCondBranch`: recognize VE branch opcode families and normalize `Cond` as `{cc, lhs, rhs}`.
  - `analyzeBranch` / `insertBranch` / `removeBranch` / `reverseBranchCondition`: CFG-facing hooks used by LLVM passes for terminator reasoning and rewriting.
  - `copyPhysReg`, `copyPhysSubRegs`, `IsAliasOfSX`: select copy sequences by register class, including scalar, vector mask, VM512, and `F128`.
  - `isLoadFromStackSlot` / `isStoreToStackSlot` and `storeRegToStackSlot` / `loadRegFromStackSlot`: recognize and materialize direct frame-index accesses, including pseudo ops like `LDQrii`, `LDVMrii`, `LDVM512rii`.
  - `foldImmediate`: peephole-folds `ORim` / `LEAzii` immediates into rr-users by switching to `ri`, `ir`, or `rm` forms for a hardcoded opcode set.
  - `getGlobalBaseReg`: reserves `%s15`/`SX15` as GOT base and inserts `GETGOT` in the entry block via `VEMachineFunctionInfo`.
  - `expandPostRAPseudo`: lowers pseudos after register allocation, notably stack growth probes, VM512 logical ops, `LVMy*`/`SVMyi`, and pseudo `VFMK`.
  - `expandExtendStackPseudo`, `expandGetStackTopPseudo`: custom ABI/runtime lowering around stack-limit probing and VE stack-top calculation.

- Dependencies and configuration:
  - Pulls in `VEInstrInfo.h`, `VE.h`, `VEMachineFunctionInfo.h`, `VESubtarget.h`, plus core CodeGen classes like `MachineBasicBlock`, `MachineFrameInfo`, `MachineInstrBuilder`, `MachineMemOperand`, `MachineRegisterInfo`.
  - Uses generated instruction metadata from `VEGenInstrInfo.inc`.
  - Depends on VE register classes/opcodes/condition enums defined elsewhere, especially `VE::...`, `VECC::...`, and register class membership checks.

- Integration role:
  - This is the imperative backend glue between TableGen-defined instruction forms and LLVM generic passes.
  - Branch hooks support block layout, tail duplication, and CFG cleanup.
  - Stack-slot helpers drive register allocator spill/reload generation.
  - Pseudo expansion bridges target-independent IR/MIR pseudos into concrete VE machine instructions once register allocation and frame information are known.

- Risks / edge cases visible here:
  - Branch recognition is intentionally narrow: assertions reject some branch families (“word/double/float always” indirect/unconditional forms) because the lowering expects only long variants.
  - `insertBranch` assumes condition vectors have exactly 0 or 3 operands and only partially validates operand kinds.
  - `copyPhysReg` hardcodes `SX16` as a temporary for vector copies; comment notes register scavenging would be better.
  - `foldImmediate` is a hand-maintained whitelist; unsupported opcodes or i32 paths remain unfused, and correctness depends on exact operand positions/commutability assumptions.
  - `expandExtendStackPseudo` mutates CFG and emits a monitor call sequence with fixed architectural registers (`SX61`-`SX63`, `%sp`, `%sl`, `%tp` aliases); ABI changes would require synchronized updates.
  - VM512 expansion assumes the upper/lower physical register mapping formula in `getVM512Upper/Lower`.

- Study notes:
  - Read this with the branch multiclasses in `VEInstrInfo.td`; the C++ opcode-family checks mirror those generated names.
  - The post-RA pseudo expansion paths are where VE-specific ABI/runtime behavior becomes concrete; they are high-value when tracing stack growth, VM512 masks, or GOT setup.
  - `foldImmediate` is the main local peephole optimization in this file and shows which VE immediates are “cheap” enough to encode directly.
