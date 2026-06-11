# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCGenRegisterBankInfo.def

Source group: `group-006547-3704a54b826d`
Grouped report: `Docs/researches/groups/group-006547-3704a54b826d_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCGenRegisterBankInfo.def`
- Purpose: static register-bank mapping tables used by `PPCRegisterBankInfo` in GlobalISel-style bank assignment/copy mapping.
- Important symbols/configuration:
  - `PartMappings[]` defines primitive bank slices:
    - GPR 32/64
    - FPR 32/64
    - VEC 128
    - CR 4
  - `ValMappings[]` provides prebuilt `ValueMapping` bundles, mostly 3-entry breakdowns for normal instructions.
  - `getValueMapping(PartialMappingIdx)`: returns the corresponding mapping.
  - `BankIDToCopyMapIdx[]`: maps runtime bank IDs to one of the partial mapping enums.
  - `getCopyMapping(DstBankID, SrcBankID, Size)`: currently returns the destination-style mapping even for cross-bank copies.
- Dependencies:
  - Uses `RegisterBankInfo` types and PowerPC register-bank IDs (`PPC::GPRRegBank`, `FPRRegBank`, `VECRegBank`, `CRRegBank`).
- Integration role:
  - Provides the static data queried by bank selection/copy legalization, but only for a very small type/bank set.
- Risks:
  - The file itself marks the logic “too simple”; `getCopyMapping` largely ignores `Size` and real cross-bank conversion semantics.
  - No explicit copy mapping for CR appears in `BankIDToCopyMapIdx`, so coverage is narrower than `PartMappings` suggests.
- Study notes:
  - Treat this as a placeholder/manual companion to what TableGen should eventually synthesize.
  - The indexing scheme matters: `ValMappings` is packed in triples, and `getValueMapping`/`getCopyMapping` compute offsets manually.
