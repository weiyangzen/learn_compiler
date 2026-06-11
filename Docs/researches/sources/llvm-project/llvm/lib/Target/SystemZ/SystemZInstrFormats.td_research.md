# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrFormats.td

Source group: `group-006592-524ced5e103a`
Grouped report: `Docs/researches/groups/group-006592-524ced5e103a_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrFormats.td`
- Purpose: foundational TableGen schema for the SystemZ backend. It defines instruction base metadata, raw encoding formats, condition-code mnemonic variants, semantic instruction builder classes, pseudo instructions, aliases, and mapping tables used to relate opcode families.
- Important symbols/configuration:
  - `InstSystemZ` is the root class. It sets `Namespace`, operand DAGs, `Size`, `Pattern`, normalized `AsmString`, default side-effect/load/store flags, and packs backend-specific properties into `TSFlags`.
  - String keys such as `DispKey`/`DispSize`, `OpKey`/`OpType`, `MemKey`/`MemType`, and `NumOpsKey`/`NumOpsValue` drive cross-instruction mappings and pseudo-to-real lowering.
  - `TSFlags` bit layout is explicitly assigned for load/store simplicity, 20-bit offsets, indexed addressing, 128-bit pseudos, access size, CC behavior, logical/arithmetic distinction, and signed-wrap-sensitive CC semantics.
  - `InstrMapping` defs like `getDisp12Opcode`, `getDisp20Opcode`, `getMemOpcode`, `getTargetMemOpcode`, and `getTwoOperandOpcode` are the lookup tables other backend code can query.
  - Format classes (`InstE`, `InstRR`, `InstRX*`, `InstRXY*`, `InstVRI*`, `InstVRR*`, etc.) encode exact bit placement for operands. Vector formats consistently split the fifth register bit out into later instruction bits.
  - `DirectiveInsn*` classes provide `.insn`-style assembly forms by exposing the encoding fields directly.
  - `CondVariant`, `CV`, `ICV`, and `MnemonicCondBranchAlias` encapsulate condition-mask suffixes, alternate mnemonics, and dialect-specific naming (`gnu` vs `hlasm`).
  - The large family of semantic helper classes (`Unary*`, `Binary*`, `Compare*`, `Cond*`, `Load*`, `Store*`, `CmpSwap*`, `Pseudo`, `Alias`, etc.) tie encodings to SelectionDAG patterns, operand constraints, and memory effects.
- Dependencies:
  - Relies on LLVM TableGen infrastructure such as `Instruction`, `InstrMapping`, `MnemonicAlias`, `RegisterOperand`, `TypedReg`, `SDPatternOperator`, and many operand/addressing-mode defs (`bdaddr12only`, `bdxaddr20only`, `pcrel32`, `cond4`, `VR128`, `GR64`, `CC`, feature predicates).
  - Comments explicitly reference out-of-line lowering/expansion hooks in `SystemZTargetLowering::EmitInstrWithCustomInserter()` and `SystemZInstrInfo::expandPostRAPseudo()`.
- Integration role: this is the backend’s instruction-definition framework. Other SystemZ `.td` files consume these classes to declare concrete opcodes, while assembler/disassembler behavior, instruction selection, memory folding, and post-RA pseudo expansion all depend on the metadata conventions established here.
- Risks:
  - The file is highly string-keyed and convention-driven; mismatched `DispKey`/`MemKey`/`OpKey` values would break mappings silently.
  - Operand ordering is intentionally architecture-manual-oriented rather than always assembly-oriented, so wrapper classes must be chosen carefully.
  - Manual bit slicing and replicated format families create a high maintenance burden, especially for vector encodings and condition-mask variants.
  - `TSFlags` packing is a backend contract; changing bit assignments would ripple into C++ consumers.
- Study notes:
  - Read in layers: `InstSystemZ` -> `InstrMapping` -> raw format classes -> condition-mask helpers -> semantic helper classes -> pseudos/aliases.
  - For any concrete instruction elsewhere, identify its format class first, then its semantic wrapper, then any `DispKey`/`MemKey` relationship.
  - The conditional-instruction pattern usually comes in three forms: codegen form with embedded mask, raw assembly form with explicit mask operand, and fixed-mask mnemonic variants.
