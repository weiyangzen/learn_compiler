# Research: sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreMCAsmInfo.h

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreMCAsmInfo.h`
Declares `XCoreMCAsmInfo`, a small `MCAsmInfoELF` subclass with an out-of-line `anchor()` and target-specific constructor.

Integration role is purely type exposure for target-MC registration. Study note: the out-of-line anchor preserves a key function/RTTI anchor pattern common in LLVM MC info classes.
