# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrFuture.td

Source group: `group-006549-676fceaee042`
Grouped report: `Docs/researches/groups/group-006549-676fceaee042_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrFuture.td`
Purpose: defines “ISA Future” PowerPC instructions, including scalar/system ops, prefixed immediate forms, future vector/paired-vector crypto and arithmetic ops, plus SelectionDAG patterns and assembly aliases.

Important symbols/configuration:
- New helper formats tailor future encodings on top of base `I`: `XForm_RS5`, `XOForm_RTAB5_L1`, `VXForm_VRTB5_*`, `VXForm_VRTAB5`, `XX3Form_*`, `8RR_XX4Form_XTABC6_P`, `MLS_DForm_R_SI32_RTA5`.
- `multiclass XOForm_RTAB5_L1r` emits normal and record forms together, setting `BaseName` and `RecFormRel`; `_rec` definitions additionally set `Defs = [CR0]`.
- Predicate partitioning is central:
  - `[IsISAFuture]` for scalar/system forms like `SUBFUS`, `TLBSYNCIO`, `TLBIEP`, `MTLPL`.
  - `[IsISAFuture, PrefixInstrs]` for prefixed immediate `PADDIS`/`PADDIS8`.
  - `[HasFutureVector]` for new vector loads/stores, unpack/compare, AES/GF/ECC/PQC ops.
  - `[HasFutureVector, PairedVectorMemops]` gates paired-vector instructions/patterns.
- `Interpretation64Bit = 1` plus `isCodeGenOnly = 1` is used for 64-bit-only twins such as `TLBIEP8`, `MTLPL8`, `PADDIS8`.

Dependencies/integration:
- Reuses base forms from `PPCInstrFormats.td` such as `XX1Form_memOp`, `XForm_RSB5_UIMM2`, and register classes like `gprc`, `g8rc`, `vsrc`, `vsrprc`.
- SelectionDAG patterns bind new instructions to PPC intrinsics (`int_ppc_*`), generic ops (`add`, `sub`, `mul`, `rotl`), and load/store nodes.
- `COPY_TO_REGCLASS` with `RCCp.*ToVSRC` mediates register-class adaptation for VSX/paired-vector instructions.
- Aliases expose friendlier mnemonics (`plis`, `psubis`, fixed AES key-size names, `xxgfmul128gcm/xts`).

Risks:
- Many ops rely on immediate subfields (`u1imm/u2imm/u3imm`, `M`, `P`, `S*`), so assembler/parser and pattern typing must stay aligned.
- 32-bit/64-bit paired definitions share mnemonics; `Interpretation64Bit` is what lets relation tables disambiguate them.
- Some vector patterns intentionally use high `AddedComplexity = 400` to beat older AltiVec matches; this is powerful but can create surprising selection precedence.
- Prefixed forms encode PC-relative behavior through `PCRel`/`isPCRel`; any mismatch here affects relocation semantics, not just instruction matching.

Study notes:
- Read by predicate blocks rather than top-to-bottom; each block represents a feature gate exposed by subtarget flags.
- The anonymous `Pat` sections are as important as the `def`s: they show which LLVM IR/intrinsics actually reach these instructions.
- Good anchor instructions for study: `PADDIS`, `LXVPRL`, `XXAESENCP`, `XXGFMUL128`, `XVADDUWM`, `XXMULMUL`.
