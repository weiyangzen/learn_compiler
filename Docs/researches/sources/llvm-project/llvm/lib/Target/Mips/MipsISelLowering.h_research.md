# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsISelLowering.h

Source group: `group-006535-afcfd3e3661e`
Grouped report: `Docs/researches/groups/group-006535-afcfd3e3661e_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsISelLowering.h`
- Purpose: declares the MIPS `TargetLowering` surface and inlines the common address-materialization helpers used across PIC/non-PIC, GOT, GP-relative, TLS-import, and DLL-import lowering.
- Important symbols/configuration: `MipsTargetLowering` stores `Subtarget`, cached `ABI`, and `isMicroMips`; exposes major overrides for legality, lowering, asm constraints, calling convention handling, custom inserters, and register-name resolution; leaves `isEligibleForTailCallOptimization` abstract for concrete MIPS16/SE subclasses.
- Dependencies/integration: depends on MIPS ABI/base/MC target headers, `TargetLowering`, `SelectionDAG`, and `MipsSelectionDAGInfo`. The header is the contract between generic LLVM codegen and MIPS-specific lowering code in the `.cpp`, while also providing template helpers that other lowering paths call directly.
- Notable helpers: `getAddrLocal`, `getAddrGlobal`, `getAddrGlobalLargeGOT`, `getAddrNonPIC`, `getAddrNonPICSym64`, `getAddrGPRel`, `getDllimportSymbol`, and `getDllimportVariable` encode relocation recipes in DAG form. These are central to how `lowerGlobalAddress`, `lowerJumpTable`, `lowerConstantPool`, and call lowering assemble symbol references.
- Integration role: acts as the map of all lowering/custom-expansion responsibilities: call/return lowering, byval and vararg support, unaligned load/store lowering, atomic pseudo emission, pseudo-select CFG expansion, and inline asm operand/register interpretation.
- Risks: many relocation-building helpers live inline in the header, so subtle flag mistakes affect many code paths at once. The API surface is broad and feature interactions are hidden behind subtarget checks, so readers need the `.cpp` to understand when a declaration is actually exercised.
- Study notes: use the header to find categories of responsibility and helper names, then jump to the corresponding `.cpp` definitions. The public/protected/private split is meaningful: public overrides are LLVM entry points, protected helpers build shared lowering fragments, private methods implement concrete lowering mechanics.
