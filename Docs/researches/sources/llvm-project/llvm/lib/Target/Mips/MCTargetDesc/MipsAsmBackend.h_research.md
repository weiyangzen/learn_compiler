# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsAsmBackend.h

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsAsmBackend.h`
- Declares `MipsAsmBackend`, a subclass of `MCAsmBackend` holding `Triple TheTriple` and `bool IsN32`.
- Public overrides are exactly the backend contract points used in the `.cpp`: object writer creation, fixup application, fixup-kind lookup/info, and nop-data emission.
- Integration role: this is the MC-layer object-format/relocation backend instantiated from target registration.
- Study note: the constructor encodes endianness directly from the triple; there is no separate runtime endianness toggle here.
