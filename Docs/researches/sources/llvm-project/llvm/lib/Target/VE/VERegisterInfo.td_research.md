# Research: sources/llvm-project/llvm/lib/Target/VE/VERegisterInfo.td

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VERegisterInfo.td`
- Purpose: TableGen source for VE register definitions, subregister structure, aliases, and register classes.
- Important symbols/configuration: defines scalar regs (`SW*`, `SF*`, `SX*`), 128-bit paired regs (`Q*`), vector regs (`V*`, `VIX`), mask regs (`VM*`, `VMP*`), and subreg indices like `sub_even`, `sub_odd`, `sub_vm_even`, `sub_vm_odd`; special alt names include `sl`, `fp`, `lr`, `sp`, `tp`, `got`, `plt`.
- Dependencies/integration: feeds generated register enums/classes used by `VERegisterInfo.cpp`, instruction defs, and DWARF mappings. `VM512` is modeled as paired `VM` registers through `VMP*`.
- Risks/study notes: comments expose intentional aliasing hacks, notably `SF#I` aliased to `SW#I` “temporary to avoid register allocation problem”; register allocation order is explicitly encoded in class definitions and matters for ABI-sensitive behavior.
