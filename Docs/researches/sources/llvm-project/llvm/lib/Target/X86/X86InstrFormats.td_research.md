# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrFormats.td

Source group: `group-006622-2de9527bb29f`
Grouped report: `Docs/researches/groups/group-006622-2de9527bb29f_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrFormats.td`
- Purpose: defines the foundational TableGen enums/classes that encode x86 instruction format, immediates, FP form, execution domain, prefixes, maps, encodings, and TSFlags layout.
- Important symbols/config: `Format`, `ImmType`, `FPFormat`, `Domain`, `CD8VForm`, `Prefix`, `Map`, `Encoding`, `OperandSize`, `AddressSize`, `ExplicitOpPrefix`, and especially `class X86Inst`, which maps all of these into `TSFlags` bits.
- Dependencies: this is a base-definition file consumed by many other `.td` files. It does not depend on the target-specific instructions declared later, but they depend on it for `Form`, `OpMap`, `OpEnc`, `hasEVEX_*`, `hasTwoConditionalOps`, etc.
- Integration role: establishes the bit-level metadata contract that later C++ code reads through `TSFlags` helpers, so it is a bridge between TableGen declarations and runtime backend logic.
- Risks: TSFlags bit assignments are brittle and explicitly must stay in sync with `X86BaseInfo.h`; adding new fields changes both TableGen and C++ consumers. `OpPrefix`’s `PS`/`NoPrfx` distinction is intentionally lossy in TSFlags.
- Study notes: treat `X86Inst` as the key artifact. The earlier enum definitions matter mainly because they feed the final `TSFlags` packing at the bottom.
