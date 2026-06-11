# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrAltivec.td

Source group: `group-006548-219124b8b484`
Grouped report: `Docs/researches/groups/group-006548-219124b8b484_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrAltivec.td`
- Purpose: defines Altivec/VMX instruction patterns, shuffle recognizers, intrinsic mappings, and later ISA extensions (P8/P9 crypto, quadword, compare-not-equal, insert/extract, BCD-style vector ops).
- The file’s most important dependency is on `PPCISelLowering.h`: many `PatFrag`s call `PPC::isVPK*ShuffleMask`, `isVMRG*ShuffleMask`, `isVSLDOIShuffleMask`, `isSplatShuffleMask`, and `get_VSPLTI_elt`. This is the direct lowering-to-TableGen contract for vector shuffle recognition.
- Key configuration gates are `HasAltivec`, `HasP8Altivec`, `HasP8Crypto`, and `HasP9Altivec`. Endianness is handled structurally via separate unary/swapped shuffle fragments, not by generic patterns.
- Important symbols: helper classes like `VA1a_Int_Ty`, `VX1_Int_Ty`, `VX2_Int_SP`, and `VCMP`; special pattern fragments like `desugared_fneg`, `VSRVSRO`, and constant/splat fragments (`vecspltis*`, `immEQOneV`).
- Instruction coverage includes Altivec loads/stores (`LVX`, `STVX`, element loads/stores), vector arithmetic/logical ops, merges and packs (`VMRG*`, `VPK*`, `VUPK*`), comparisons, permutes (`VPERM`, `VSLDOI`), rotate/shift ops, reciprocal/rounding ops, and later crypto/BCD/vector-insert/extract instructions.
- Integration role: this file turns generic vector DAG nodes and PPC-specific vector intrinsics into machine instructions. It also documents a backend contract outside this subset: lane-sensitive ops must stay synchronized with `PPCVSXSwapRemoval::gatherVectorInstructions()`.
- Risks: little-endian correctness is fragile because many operations are lane-sensitive and need swapped-pattern variants; Altivec vs VSX competition is noted in comments as an active pattern-selection concern; several instructions are marked `hasSideEffects`, so incorrect purity assumptions would be unsafe.
- Study notes: read the top shuffle `PatFrag`s first, then the “Additional Altivec Patterns” section where generic DAG ops (`rotl`, `shl`, `vselect`, `bitconvert`, `avg*`, saturating add/sub) are actually tied to machine opcodes.
