# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVMakeCompressible.cpp

Source group: `group-006572-56536dd05a32`
Grouped report: `Docs/researches/groups/group-006572-56536dd05a32_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVMakeCompressible.cpp`
- Purpose: machine pass that rewrites register/offset usage to make more load/store instructions encodable in compressed forms when that reduces code size.
- Important symbols: helpers `log2LdstWidth`, `offsetMask`, `compressedLDSTOffsetMask`, `compressibleSPOffset`, `getBaseAdjustForCompression`, `isCompressedReg`, `isCompressibleLoad/Store`; analysis/transform pipeline `getRegImmPairPreventingCompression`, `analyzeCompressibleUses`, `updateOperands`, `runOnMachineFunction`.
- Dependencies/config: only runs for `minsize` functions and when `Zca` is enabled; feature-aware for `Zcb`, `Zcf`, `Zcd`, `Zclsd`, and vendor `Xqcilo`/`Xqcilia`; uses `RegScavenger` to find a compressed physical register available across the use range.
- Integration role: late size optimization pass that introduces base copies or adjusted bases so existing generic/compressed lowering can emit 16-bit encodings.
- Risks/study notes: profitability is hardcoded in terms of byte savings and differs for plain compressed ops vs `QC_E_*`; stores with large offsets deliberately avoid rewriting the value register path because that could change the address when source and base alias.
