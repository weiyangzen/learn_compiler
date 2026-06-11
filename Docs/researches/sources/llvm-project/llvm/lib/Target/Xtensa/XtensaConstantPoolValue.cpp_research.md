# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaConstantPoolValue.cpp

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaConstantPoolValue.cpp`
- Implements Xtensa machine constant-pool payload types for symbols, block addresses, MBBs, and jump tables.
- Important symbols: base `XtensaConstantPoolValue`, subclass factories `Create`, `getModifierText`, `getExistingMachineCPValue`, `hasSameValue`, `addSelectionDAGCSEId`, `print`.
- Dependencies: LLVM `MachineConstantPool`, `FoldingSetNodeID`, IR `Constant`/`BlockAddress`, `MachineBasicBlock`.
- Integration role: bridges lowering code that wants target-specific constant-pool semantics with asm printer emission of literal entries.
- Risks: base `print` is empty, so dumps are weak; `XtensaConstantPoolMBB` and `XtensaConstantPoolJumpTable` constructors ignore passed IDs and hardcode label id `0`, which may undermine equality/CSE semantics if label identity is intended; base `getExistingMachineCPValue` is fatal if called directly.
- Study notes: equality is split between subtype payload equality and base `LabelId`/`Modifier`; understand whether `LabelId` is supposed to identify load sites or pool entries, because reuse logic currently includes it.
