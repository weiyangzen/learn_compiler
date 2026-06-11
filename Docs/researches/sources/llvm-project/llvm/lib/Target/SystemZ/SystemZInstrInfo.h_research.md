# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrInfo.h

Source group: `group-006593-ee5b811dec80`
Grouped report: `Docs/researches/groups/group-006593-ee5b811dec80_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrInfo.h`

Declares the public and private interface for SystemZ instruction-info services. It is the contract between generic LLVM codegen and the SystemZ backend’s instruction semantics, plus the central definition of SystemZ-specific `TSFlags`, branch metadata, fused-compare classification, and serializable operand flags.

Important symbols and configuration:
- `namespace SystemZII` bitflags define instruction descriptor metadata consumed by `.cpp`:
  - memory-shape flags: `SimpleBDXLoad`, `SimpleBDXStore`, `Has20BitOffset`, `HasIndex`, `Is128Bit`
  - semantic flags: `CCMaskFirst`, `CCMaskLast`, `IsLogical`, `CCIfNoSignedWrap`
  - packed fields with extractors: `AccessSizeMask`, `CCValuesMask`, `CompareZeroCCMaskMask`
- `SystemZII::BranchType` and `SystemZII::Branch`: compact representation used by branch analysis/insertion.
- `SystemZII::FusedCompareType`: categories for compare+branch/return/sibcall/trap instruction selection.
- `namespace SystemZ` declarations: `getTwoOperandOpcode`, `getTargetMemOpcode`, `reverseCCMask`, and block-splitting helpers.
- `class SystemZInstrInfo`:
  - owns `SystemZRegisterInfo RI` and references `SystemZSubtarget`.
  - declares pseudo-expansion helpers and all `TargetInstrInfo` overrides.
  - exposes target-specific helpers like `getOpcodeForOffset`, `getLoadAndTest`, `getFusedCompare`, `prepareCompareSwapOperands`, `loadImmediate`, and target-flag serialization.

Dependencies and integration:
- Includes `SystemZ.h`, `SystemZRegisterInfo.h`, generated `SystemZGenInstrInfo.inc`, and LLVM machine-codegen headers.
- Serves as the bridge between TableGen-generated opcode/descriptor data and generic passes that call `TargetInstrInfo`.

Risks and edge cases:
- The `TSFlags` layout is an ABI of sorts between `.td` instruction definitions and C++ consumers; bit changes must stay synchronized with all readers.
- `Branch` assumes target operands are either MBB or register/null; misuse in new branch forms could break analysis paths.
- `getOpcodeForOffset`/`getFusedCompare`/`prepareCompareSwapOperands` expose backend policy that is easy to call incorrectly if new opcodes are added without updating the implementation.

Study notes:
- Treat this header as the map for the `.cpp` file: every major runtime transform is declared here.
- The `SystemZII` enums are especially important because many `.td` `let` properties become these bits and drive later transformations.
