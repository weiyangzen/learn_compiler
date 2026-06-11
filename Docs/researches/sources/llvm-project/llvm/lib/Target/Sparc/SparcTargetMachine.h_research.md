# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcTargetMachine.h

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcTargetMachine.h`
Purpose: declares the base SPARC target machine plus V8/V9/little-endian subclasses.

Important symbols/configuration: base class owns `TLOF` and `SubtargetMap`, overrides subtarget lookup, pass-config creation, object-file lowering, TTI, and machine-function-info creation. Derived classes are thin ABI/target identity wrappers with `anchor()`s.

Dependencies/integration: instantiated from target-registration code in `SparcTargetMachine.cpp` and consumed by LLVM target selection infrastructure.

Risks: most logic is in the `.cpp`; header mainly exposes lifetime and override structure.

Study notes: useful for seeing that SPARC shares one implementation with three target identities.
