# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrVSX.td

Source group: `group-006554-84465a29200b`
Grouped report: `Docs/researches/groups/group-006554-84465a29200b_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrVSX.td`

- Purpose: TableGen definition file for PowerPC VSX codegen. It declares custom `PPCISD` SelectionDAG nodes, reusable instruction format classes, concrete VSX instructions, DAG helper fragments, large endianness/subtarget-specific pattern tables, and final assembler aliases.

- Important symbols/configuration:
  - Custom SD types/nodes model VSX-specific lowering that generic DAG nodes cannot express cleanly: `PPClxvd2x`, `PPCstxvd2x`, `PPCld_vec_be`, `PPCst_vec_be`, `PPCxxswapd`, `PPCmfvsr`, `PPCmtvsra`, `PPCmtvsrz`, `PPCsvec2fp`, `PPCuvec2fp`, `PPCfpexth`, `PPCldsplat`, `PPCzextldsplat`, `PPCsextldsplat`, `PPCSToV`, `PPCxxperm`.
  - Predicate structure is central. Major feature gates are `HasVSX`, `HasP8Vector`, `HasP9Vector`, `HasP9Altivec`, `HasDirectMove`, `IsISA3_0`, `HasOnlySwappingMemOps`, `IsBigEndian`, `IsLittleEndian`, `IsPPC64`, `ModernAs`.
  - Reusable instruction classes such as `XX3Form_Rcr`, `XX3Form_2s`, `X_VT5_XO5_VB5*`, `XX2_*`, `XX3_XT5_XA5_XB5`, `X_XT6_RA5_RB5`, `X_XS6_RA5_RB5` encode operand classes, opcode fields, itinerary classes, and special constraints like tied operands.
  - Helper multiclass `ScalToVecWPermute` captures the repeated split between normal `scalar_to_vector` placement and the PPC-specific permuted placement `PPCSToV`.

- Dependencies visible in this file:
  - Relies heavily on target-wide TableGen infrastructure defined elsewhere: register classes like `vsrc`, `vsfrc`, `vssrc`, `vrrc`, `g8rc`; instruction form bases like `XX1Form_memOp`, `XX3Form`, `DSForm_1`, `DQ_RD6_RS5_DQ12`; predicate names; itinerary classes like `IIC_VecFP`.
  - Uses many PPC-specific DAG ops/intrinsics from other target files, e.g. `PPCvcmp_rec`, `PPCfre`, `PPCfrsqrte`, `PPCfctiwz`, `PPCfctidz`, `PPCfcfid`, `PPCbuild_fp128`, `PPCstore_scal_int_from_vsr`, and many `int_ppc_*` intrinsics.
  - Comments explicitly tie maintenance to backend passes outside this file: lane-sensitive ops must be reflected in `PPCVSXSwapRemoval::gatherVectorInstructions()`, and D-form load/store additions must update `PPCRegisterInfo::PPCRegisterInfo`’s `ImmToIdxMap`.

- Integration role:
  - This is one of the core selector description files for the PPC backend. It maps LLVM IR / SelectionDAG patterns to ISA-level VSX instructions across Power7/8/9-era feature sets.
  - It bridges architectural quirks that matter after legalization: endian-dependent vector lane ordering, VSX vs Altivec register classes, direct GPR<->VSR moves, pre-P9 “swapping mem ops”, DS/DQ/X-form load-store selection, and quad-precision/half-precision feature exposure.
  - The anonymous pattern section is especially important: it decides when semantically equivalent operations become different machine sequences depending on feature mix and byte order.

- Major content areas:
  - Baseline VSX arithmetic/logical/permutation ops: `XS*`, `XV*`, `XX*` families for scalar/vector FP math, compare, logical ops, permutes, rounding, and min/max.
  - Power8 additions: scalar SP arithmetic, direct moves (`MFVSRD`, `MTVSRD`, `MFVSRWZ`, `MTVSRWA/WZ`), more scalar loads/stores, extra logical ops.
  - Power9 additions: quad-precision ops (`*QP`), DQ/DS-form vector loads/stores (`LXV`, `STXV`, `LXSD`, `STXSD`, `LXSSP`, `STXSSP`), insert/extract word, byte-reverse, half-precision conversion support, richer scalar-load-to-vector construction patterns.
  - P9 Altivec integration: extra extraction/build-vector patterns and `VABSD*`, `VEXT*` instructions competing with older VSX/direct-move sequences.
  - ISA 3.0 direct-move extensions: `MTVSRWS`, `MTVSRDD`, `MFVSRLD`.

- Risks / maintenance hotspots:
  - Endianness handling is pervasive and easy to break. Many patterns differ only by BE/LE element numbering, especially `vector_extract`, `insertelt`, scalar-to-vector placement, and load/store splats.
  - Pre-P9 “swapping mem ops” behavior is subtle: `LXVD2X`/`STXVD2X` and custom nodes like `PPCxxswapd`, `PPCld_vec_be`, `PPCst_vec_be` exist specifically to correct or preserve lane order.
  - Several instructions are marked `hasSideEffects = 1` with `FIXME` comments “to match current behaviour”; these are likely conservatively modeled and could block optimizations or hide modeling debt.
  - Tied-operand FMA forms (`RegConstraint<"$XTi = $XT">`, `"$RSTi = $RST"`) are correctness-critical for instruction semantics.
  - Anonymous patterns are large and overlapping; selection priority depends on `AddedComplexity`, predicate partitioning, and ordering, so small edits can cause regressions in unexpected subtargets.
  - Some pattern families exist only to avoid duplicated loads or bad register-class choices (`XX3Form_2s`, `XXPERMDIs`, `XXSLDWIs`), so simplification attempts can regress codegen quality.

- Study notes:
  - Read the file in the order its header suggests: custom nodes → format classes → concrete instructions → helper DAGs → anonymous patterns → aliases.
  - Treat it as two layers: instruction inventory first, then pattern-selection policy. The latter is where most backend behavior differences live.
  - If studying vector semantics, start with helper DAG groups `MovesToVSR`, `VectorExtractions`, `ScalarLoads`, `MrgFP`, `MrgWords`; they encode the register-layout assumptions behind many later patterns.
  - For debugging a specific codegen issue, identify three axes first: type (`f32/f64/f128` or vector int), subtarget feature set (P8/P9/direct-move), and endianness. Most of the file is organized around those axes.
  - Alias section is small but useful for assembly readability and compatibility, e.g. `xxswapd`, `xxmrghd`, `xvmovdp`, `mffprd`, `mtfprd`.
