# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZOperands.td

Source group: `group-006594-f50b421fe310`
Grouped report: `Docs/researches/groups/group-006594-f50b421fe310_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZOperands.td`
Purpose: TableGen source defining SystemZ operand classes, immediate forms, PC-relative operands, memory addressing modes, and many SelectionDAG complex patterns used by instruction definitions.

Important symbols/configuration:
- Generic operand-building abstractions:
  - `ImmediateAsmOperand`, `ImmediateTLSAsmOperand`, `ImmediateOp`, `ImmOpWithPattern`, `Immediate`.
  - `PCRelAsmOperand`, `PCRelOperand`, `PCRelTLSOperand`, `PCRelAddress`.
  - `AddressAsmOperand`, `AddressOperand`, `AddressingMode`, and specialized `BDMode`, `BDXMode`, `BDLMode`, `BDRMode`, `BDVMode`, `LXAMode`.
- Immediate extraction transforms such as `LL16`, `LH16`, `HL16`, `HH16`, `LF32`, `HF32`, `SIMM8`, `UIMM8`, `SIMM16`, `UIMM32`, etc. These normalize operands into target constants without accidental sign-extension.
- Concrete immediate families:
  - `imm32*`, `imm64*`, `simm32`, `uimm32`, `imm64zx48`, etc.
  - Floating-point immediates `fpimm0`, `fpimmneg0`.
- Symbolic/branch operands:
  - `brtarget16`, `brtarget32`, BPP variants, TLS call variants `brtarget16tls`/`brtarget32tls`, `pcrel32`.
- Addressing modes:
  - Many named selectors such as `bdaddr12only`, `bdaddr20pair`, `bdxaddr12only`, `laaddr20pair`, `bdladdr12onlylen4`, `bdvaddr12only`, etc.
- Misc:
  - `cond4` models a 4-bit condition-code mask immediate.

Dependencies/integration role:
- This is foundational TableGen infrastructure consumed by instruction `.td` files like `SystemZInstrVector.td`.
- Hooks into assembler/parser/printer methods by name (`parse*`, `add*Operands`, `print*Operand`, `decode*Operand`, `getImmOpValue<...>`), so backend C++ and TableGen must stay synchronized.
- ComplexPattern selectors (`selectPCRelAddress`, `selectBDAddr...`, etc.) are implemented elsewhere in the backend.

Risks:
- Many operand definitions are stringly-coupled to C++ parser/encoder/decoder methods; renames easily break generation.
- Immediate predicates intentionally distinguish signed vs unsigned forms because the assembler is strict; using the wrong family can cause assembly failures even if the bit pattern fits.
- Address mode families encode subtle selection preferences (`Pair` vs `Only`, special suffixes like `Only128`), which directly affect instruction choice and temporary-register pressure.

Study notes:
- This file is the operand vocabulary for the target. Understanding it makes the instruction definition files much easier to read.
- The comments around addressing-mode naming conventions are especially useful for decoding later `.td` records.
