# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaConstantPoolValue.h

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaConstantPoolValue.h`
- Declares the target-specific constant-pool class hierarchy and Xtensa modifier/kind enums.
- Important definitions: `XtensaCPKind`, `XtensaCPModifier`, base accessors like `isExtSymbol`, `isBlockAddress`, `equals`, `getModifierText`, plus subclasses `XtensaConstantPoolConstant`, `XtensaConstantPoolSymbol`, `XtensaConstantPoolMBB`, `XtensaConstantPoolJumpTable`.
- Dependencies: extends LLVM `MachineConstantPoolValue`; template helper `getExistingMachineCPValueImpl` scans the pool for deduplication.
- Integration role: shared data model for `XtensaISelLowering`, branch relaxation, and `XtensaAsmPrinter`.
- Risks: `equals` includes `LabelId`, making deduplication sensitive to per-use labels; `isPrivateLinkage()` is non-const; comments describe PC-relative loads broadly, but subclasses include more than just PC-relative constants.
- Study notes: follow `classof` predicates and `equals` methods to see how TableGen/SelectionDAG-created CP objects are meant to be uniqued.
