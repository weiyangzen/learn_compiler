# Research: sources/valgrind/VEX/priv/guest_mips_toIR.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_7749942656ad_0001: lines 1-7689
- chunk_456f3ee6b98a_0002: lines 7690-14321
- chunk_5cfe26f43e61_0003: lines 14322-21108
- chunk_16bfbd2b76f8_0004: lines 21109-25100

## Synthesized Findings

### chunk_7749942656ad_0001 lines 1-7689

# Chunk Research: chunk_7749942656ad_0001

Source path: `sources/valgrind/VEX/priv/guest_mips_toIR.c`
Line range: 1-7689

## Scope

This chunk is the beginning of Valgrind VEX's MIPS-to-IR translator. It establishes the shared translation globals, register-offset maps, IR construction helpers, FPU/MSA state helpers, branch helpers, a subset of MIPS64 and Cavium instruction decoding, and the first large block of MSA instruction decoders. The chunk ends inside `msa_3R_10`, so the function and the MSA 3R decode family continue in later chunks.

## APIs and Entry Points Visible in This Chunk

- Global translator state:
  - `host_endness`, `guest_code`, `guest_PC_curr_instr`, `irsb`, `mode64`, `fp_mode64`, `fp_mode64_fre`, and `has_msa`.
  - These are configured by the outer translator entry path outside this chunk and then read by almost every helper here.
- Guest-state offset APIs:
  - `integerGuestRegOffset(UInt iregNo)` maps GPRs 0-31 to `VexGuestMIPS32State` or `VexGuestMIPS64State` offsets.
  - `floatGuestRegOffset(UInt fregNo)` maps FP registers 0-31 to MIPS32/MIPS64 guest-state offsets.
  - `accumulatorGuestRegOffset(UInt acNo)` maps MIPS32 DSP accumulator registers `guest_ac0` through `guest_ac3`.
  - `msaGuestRegOffset(UInt msaRegNo)` maps MSA vector registers `guest_w0` through `guest_w31`.
- Guest-state read/write helpers:
  - `getIReg`, `putIReg`, `getHI`, `putHI`, `getLO`, `putLO`, `getFCSR`, `putFCSR`, `getLLaddr`, `putLLaddr`, `getLLdata`, `putLLdata`, `getMSACSR`, `putMSACSR`, `getULR`.
  - `getFReg`, `putFReg`, `getDReg`, and `putDReg` implement FPU register access across 32-bit, 64-bit, FRE, and MSA-aliasing modes.
  - `getWReg` and `putWReg` access MSA `V128` registers; `putWReg` also mirrors the low 64 bits into the corresponding FP register.
  - Non-static helpers exported to other parts of this translation file or included helper code include `getAcc`, `getDSPControl`, `getIReg`, `putIReg`, `mkNarrowTo32`, `putLO`, and `putHI`.
- IR construction helpers:
  - Bit packing macros `BITS2` through `BITS8`.
  - Load/store address macros including `LOAD_STORE_PATTERN`, `LOAD_STORE_PATTERN_MSA`, `LOADX_STORE_PATTERN`, and unaligned-load helper patterns.
  - Common ALU/shift macros such as `SXXV_PATTERN`, `SXX_PATTERN`, `ALU_PATTERN`, and 64-bit variants.
  - Width helpers `mkNarrowTo8`, `mkNarrowTo16`, `mkNarrowTo32`, `mkWidenFrom32`, `narrowTo`, `mkSzImm`, `mkSzConst`, `mkSzAddr`, and `mkSzOp`.
  - Floating reinterpretation helpers `getLoFromF64`, `getHiFromF64`, and `mkWidenFromF32`.
- Control-flow helpers:
  - `branch_or_jump`, `is_Branch_or_Jump_and_Link`, and `branch_or_link_likely` classify raw instruction words from `guest_code`.
  - `jmp_lit32`, `jmp_lit64`, `putPC`, `mips_next_insn_if`, `dis_branch_likely`, `dis_branch`, and `dis_branch_compact` generate PC updates and `IRStmt_Exit` control flow.
  - `dis_instr_branch` handles a subset of MIPS64 regimm branches.
- Instruction decoder helpers visible in this range:
  - `dis_instr_shrt` handles MIPS64 doubleword shifts and rotates.
  - `dis_instr_CCondFmt` handles FPU compare instructions `C.cond.S` and `C.cond.D`.
  - `dis_instr_CVM` handles Cavium OCTEON-specific instructions, indexed loads, and atomics.
  - MSA decoder blocks include `msa_I8_logical`, `msa_I8_branch`, `msa_I8_shift`, `msa_I5_06`, `msa_I5_07`, `msa_BIT_09`, `msa_BIT_0A`, `msa_3R_0D`, `msa_3R_0E`, `msa_3R_0F`, and the beginning of `msa_3R_10`.

## Control Flow

- The chunk mostly defines helper routines called by later top-level decode functions. The top-level dispatcher `disInstr_MIPS` and most opcode-family dispatchers are not in this chunk.
- Raw instruction fetch uses `getUInt`, which builds a 32-bit instruction word from `guest_code` according to compile-time `_MIPSEL` or `_MIPSEB`.
- Branch classification helpers decode opcode, `rt`, function, and coprocessor format fields via macros from `mips_defs.h`/`guest_mips_defs.h`. These helpers identify normal branches, jumps, link branches, likely branches, FPU branches, MSA branches, R6 FPU branches, DSP `bposge32`, and Cavium bit branches.
- Branch IR generation has two styles:
  - Delay-slot-aware branches create an `IRStmt_Exit` through an out-parameter and let surrounding translation handle sequencing.
  - Compact branches stop the block immediately, set `dres->whatNext`, emit guarded exits, and write the fall-through PC.
- FPU compare decoding maps VEX floating compare results into MIPS FCSR condition bits. It builds intermediate MIPS condition masks and then uses `setFPUCondCode`.
- Cavium atomics use a load, construct a new value, emit `IRStmt_CAS`, and then call `jump_back` with `Ijk_Yield` if the compare-and-swap failed. This models retry/yield behavior at the current PC.
- MSA decoders are table-like nested switches:
  - Each function extracts an operation group, data format (`df`), source vector `wt`, or immediate fields from `cins`.
  - Each decoded case emits a `DIP` disassembly string, allocates VEX temporaries, reads `w` registers, builds vector IR operations, and writes `wd`.
  - Unsupported operation/format combinations return `-1`; successful decodes return `0`.

## State and Side Effects

- GPR zero is special-cased in `getIReg` and `putIReg`: reads return literal zero and writes to register 0 are ignored.
- `putLO` and `putHI` update both architectural LO/HI and MIPS32 DSP accumulator 0 halves, preserving compatibility between regular MIPS32 multiply/divide state and DSP accumulator state.
- `calculateFCSR` and `calculateMSACSR` call dirty helpers:
  - `mips_dirtyhelper_calculate_FCSR_fp64`
  - `mips_dirtyhelper_calculate_FCSR_fp32`
  - `mips_dirtyhelper_calculate_MSACSR`
  They explicitly declare guest-state reads through `IRDirty::fxState` and then write the returned CSR value.
- FPU state is mode-sensitive:
  - `fp_mode64` changes FP register type between `F32` and `F64`.
  - `fp_mode64_fre` causes writes to odd/even neighboring FP slots to maintain FRE register aliasing behavior.
  - `has_msa` causes FP writes to mirror into MSA vector registers when FP64 mode is active.
- MSA state is represented as `Ity_V128`, but `putWReg` also writes the corresponding FP register from the low 64 bits. This creates a deliberate alias between MSA and FP state.
- `get_IR_roundingmode` and `get_IR_roundingmode_MSA` translate MIPS two-bit rounding modes from `FCSR`/`MSACSR` into VEX IR rounding-mode encoding.
- Load/store and atomic helpers choose address/data widths from `mode64` and memory endianness from `_MIPSEL`/`_MIPSEB`.

## Dependencies

- VEX IR APIs and types from `libvex_ir.h`, including `IRSB`, `IRExpr`, `IRTemp`, `IRStmt`, `IRDirty`, `IRCAS`, `IROp`, `IRConst`, `IRJumpKind`, and helper constructors such as `binop`, `unop`, `mkU32`, `mkU64`, `newTemp`, `assign`, `stmt`, `load`, and `mkIRCAS`.
- Guest-state layouts from `libvex_guest_mips32.h` and `libvex_guest_mips64.h`.
- Decode-field and sign-extension helpers from `guest_mips_defs.h` and `mips_defs.h`, including `get_opcode`, `get_rs`, `get_rt`, `get_rd`, `get_sa`, `get_function`, `get_fmt`, `get_FC`, `get_fs`, `get_ft`, `get_cond`, `get_imm`, `get_code`, `get_msb`, `get_lsb`, `extend_s_*`, and `toUInt`.
- Generic VEX translation infrastructure from `guest_generic_bb_to_IR.h`, `main_util.h`, and `main_globals.h`, including `DIP`, `vassert`, `vpanic`, `vex_printf`, `vex_bzero`, and IR environment access through `irsb->tyenv`.
- Dirty helper functions declared elsewhere:
  - `mips_dirtyhelper_calculate_FCSR_fp64`
  - `mips_dirtyhelper_calculate_FCSR_fp32`
  - `mips_dirtyhelper_calculate_MSACSR`
- Later chunks depend on the helper APIs defined here for all remaining MIPS and MSA decoding.

## Notable Instruction Coverage in This Chunk

- MIPS64 shifts/rotates: `DSRL`, `DROTR`, `DSRL32`, `DROTR32`, `DSRLV`, `DROTRV`, `DSLL`, `DSLL32`, `DSLLV`, `DSRA`, `DSRA32`, `DSRAV`.
- FPU compare: `C.cond.S` and `C.cond.D`, with all 16 condition codes.
- Branch subset: `BLTZ`, `BGEZ`, `BGEZAL`, and `BLTZAL` in `dis_instr_branch`, plus general branch classification helpers.
- Cavium OCTEON/OCTEON2:
  - Atomic add/increment/decrement/set/clear/swap word and doubleword forms.
  - `DMUL`, `BADDU`, `POP`, `DPOP`, `CINS`, `CINS32`, `EXTS`, `EXTS32`, `SNE`, `SEQ`, `SEQI`, `SNEI`.
  - Indexed loads `LWX`, `LHX`, `LDX`, `LBUX`, `LWUX`, `LHUX`, `LBX`.
- MSA immediate/vector blocks:
  - I8 logical and bit-select forms: `ANDI.B`, `ORI.B`, `NORI.B`, `XORI.B`, `BMNZI.B`, `BMZI.B`, `BSELI.B`, `SHF.B/H/W`.
  - I5/I10 immediate arithmetic/compare/load forms: `ADDVI`, `SUBVI`, `MAXI_S/U`, `MINI_S/U`, `CEQI`, `CLTI_S/U`, `CLEI_S/U`, `LDI`.
  - BIT immediate forms: shifts, bit clear/set/negate, bit insert left/right, signed/unsigned saturation, rounded arithmetic/logical shifts.
  - 3R vector forms: shifts, bit operations, insert operations, vector add/sub/min/max/absolute min/max, compare equal/less-than/less-or-equal, and the beginning of absolute add/saturating add/average operations.

## Risks and Edge Cases

- The global translator state makes helper correctness dependent on proper setup by the outer dispatcher. Incorrect `mode64`, `fp_mode64`, `fp_mode64_fre`, `has_msa`, or `guest_PC_curr_instr` setup would silently change emitted IR.
- Many offset functions are large manual switch tables over guest-state fields. They are straightforward but high-maintenance if guest-state layouts change.
- `calculateFCSR` and `calculateMSACSR` rely on accurate `fxState` declarations. Missing or undersized state ranges could affect optimization or correctness around dirty helper calls. The MSA helper marks each vector register read as `sizeof(ULong)` even though MSA registers are `V128`, which is worth validating against VEX dirty-helper conventions.
- The FPU/MSA aliasing behavior in `putFReg`, `putDReg`, and `putWReg` is subtle and endianness-sensitive. FRE odd/even register mirroring and MSA vector mirroring are likely regression-prone.
- Branch helpers mix 32-bit and 64-bit address arithmetic. `mkSzAddr` sign-extends 32-bit addresses for 32-bit mode, so callers must pass intended MIPS effective targets rather than raw host-sized values.
- `jump_back` always emits an `IRConst_U64` target even though `OFFB_PC` may refer to a 32-bit PC field in MIPS32 builds. The Cavium atomic helpers appear mostly 64-bit-oriented, but this deserves cross-checking with callers and build targets.
- Several MSA implementations synthesize constants by shifting replicated immediates into `ULong`. Signed-immediate cases often depend on C cast behavior such as `char stemp = ((int)tmp << 27) >> 27`; portability and compiler assumptions matter.
- Some vector average/saturation expressions are hand-expanded rather than using one VEX op. These are sensitive to lane width and rounding semantics, especially around signed values and maximum negative values.
- The chunk contains no direct tests or validation hooks; correctness is inferred from generated IR patterns and later execution.

## Unresolved Cross-Chunk References

- The outer dispatcher that sets `host_endness`, `guest_code`, `guest_PC_curr_instr`, `irsb`, `mode64`, `fp_mode64`, `fp_mode64_fre`, and `has_msa` is outside this chunk.
- The main MIPS decode functions that call `dis_instr_shrt`, `dis_instr_CCondFmt`, `dis_instr_branch`, `dis_instr_CVM`, and the MSA helpers are outside this chunk.
- `disMSAInstr_MIPS_WRK` and the mapping from MSA opcode fields to `msa_I8_*`, `msa_I5_*`, `msa_BIT_*`, and `msa_3R_*` helpers are outside this chunk.
- `msa_3R_10` starts at line 7001 but is incomplete at line 7689. This chunk covers `ADD_A`, `ADDS_A`, `ADDS_S`, `ADDS_U`, `AVE_S`, `AVE_U`, `AVER_S`, and the beginning of `AVER_U`; the rest of `AVER_U` and the function return/closing logic continue in the next chunk.
- The remaining MSA 3R groups (`msa_3R_11` onward), MSA element/vector/2R/2RF/load/store decoders, and top-level MIPS opcode-family decoders are in later chunks.
- Dirty helper implementations and declarations for MIPS FCSR/MSACSR calculations are outside this file range.
- The guest-state struct definitions and field aliasing contracts for FP/MSA/DSP registers are in included headers, not visible here.


### chunk_456f3ee6b98a_0002 lines 7690-14321

# Chunk Research: chunk_456f3ee6b98a_0002

Source: `sources/valgrind/VEX/priv/guest_mips_toIR.c`
Line range: 7690-14321

## Scope

This chunk starts at the tail of `msa_3R_10` and then covers MIPS MSA translation helpers from `msa_3R_11` through `msa_3R_1C`, plus the first part of `msa_ELM`. The ending line cuts off inside the `COPY_S.W` case of `msa_ELM`, so the `msa_ELM` implementation is incomplete in this chunk.

## APIs and Decoder Helpers

- `msa_3R_11(UInt cins, UChar wd, UChar ws)` decodes 3R opcode `0x11`. It extracts `operation`, `df`, and `wt` from `cins`, translates saturating subtract and absolute subtract variants, writes vector register `wd`, and returns `0` or `-1` for unsupported encodings.
- `msa_3R_12(UInt cins, UChar wd, UChar ws)` decodes 3R opcode `0x12`. It covers vector multiply, multiply-add/subtract, signed/unsigned divide, and signed/unsigned modulus.
- `msa_3R_13(UInt cins, UChar wd, UChar ws)` decodes 3R opcode `0x13`. It implements dot-product and dot-product accumulate/subtract operations for signed and unsigned H/W/D element sizes.
- `msa_3R_14(UInt cins, UChar wd, UChar ws)` decodes 3R opcode `0x14`. It implements shift-left double by scalar register index, splat by scalar register index, pack even/odd, and interleave lane operations.
- `msa_3R_15(UInt cins, UChar wd, UChar ws)` decodes 3R opcode `0x15`. It implements vector shuffle, rounded arithmetic/logical shifts, and horizontal add/subtract operations.
- `msa_3R_1A(UInt cins, UChar wd, UChar ws)` decodes 3R opcode `0x1A`. It implements floating compare/set predicates that update MSACSR and write predicate masks into `wd`.
- `msa_3R_1B(UInt cins, UChar wd, UChar ws)` decodes 3R opcode `0x1B`. It implements vector floating arithmetic, fused multiply-add/subtract, exponent/format conversion, fixed-point conversion, floating min/max, and absolute-value min/max variants.
- `msa_3R_1C(UInt cins, UChar wd, UChar ws)` decodes 3R opcode `0x1C`. It implements additional floating predicates and signed Q-format multiply/accumulate/subtract operations with saturation and rounding variants.
- `msa_ELM(UInt cins, UChar wd, UChar ws)` starts the MSA ELM opcode group. This chunk covers `CFCMSA`, `CTCMSA`, `MOVE.V`, immediate shift/splat element operations, and `COPY_S.B/H` plus the beginning of `COPY_S.W`.

## Control Flow

The helpers are table-like decoders. Each extracts opcode fields from `cins`, enters a top-level `switch (operation)` or encoded ELM switch, then enters a nested `switch (df)` for element width. Successful cases emit VEX IR through `assign`, `putWReg`, `putIReg`, `stmt`, and `IRStmt_Dirty`, then `break`; invalid combinations return `-1`. Complete helpers return `0` after their switch.

For integer MSA 3R helpers, the common pattern is:

- read source vector registers with `getWReg(ws)`, `getWReg(wt)`, and sometimes the accumulator/destination register `getWReg(wd)`;
- create `IRTemp`s with `newTemp`;
- build lane-wise `Iop_*` vector expressions;
- write the translated result to `wd` with `putWReg`.

`msa_3R_12` has loop-based scalar lane extraction for B/H/W divide and modulus. The implementation extracts each lane into `IRTemp tmp[]`, performs scalar `DivS32`, `DivU32`, `DivModS32to32`, or `DivModU32to32`, masks and shifts the result, then reconstructs a V128 using `Iop_8HLto16`, `Iop_16HLto32`, `Iop_32HLto64`, and `Iop_64HLtoV128`. D-lane modulus is synthesized as `a - b * (a / b)` using 64-bit scalar operations.

`msa_3R_13` computes dot-product families by looping over source lanes in pairs. It emits per-output-lane multiply-wide operations (`MullS8`, `MullU8`, `MullS16`, `MullU16`, `MullS32`, `MullU32`), adds the pair products, and either writes the packed result or adds/subtracts it from the old `wd` value for DPADD/DPSUB.

`msa_3R_14` mixes direct vector op lowering with hand-built element selection:

- `SLD` uses scalar register `wt` as the shift count, masked per element width and narrowed with `mkNarrowTo32`.
- `SPLAT` reads an element index from scalar register `wt` and repeatedly extracts the same element into all lanes.
- Pack and interleave cases map directly to VEX lane pack/interleave ops.

`msa_3R_15` includes the most branchy integer-vector control flow in this chunk. `VSHF` reads selector bytes from old `wd` and selects lanes from `wt` or `ws` when selector bits allow, otherwise emits zero. `SRAR` and `SRLR` implement rounded arithmetic/logical shifts by forming a shifted base result and an added rounding bit with masks that suppress rounding for zero shift counts. Horizontal add/subtract cases take high or low halves of operands via fixed shifts and then add/subtract.

Floating helpers call `calculateMSACSR(ws, wt, <instruction>, 2)` before writing their vector result. Compare/set helpers in `msa_3R_1A` and `msa_3R_1C` combine VEX floating comparison masks (`CmpUN`, `CmpEQ`, `CmpLT`, `CmpLE`) with boolean vector ops for ordered/unordered predicate semantics. Arithmetic helpers in `msa_3R_1B` call `get_IR_roundingmode_MSA()` and use vector FP triops or scalar lane loops for fused operations.

`msa_ELM` first recognizes whole encoded subopcodes:

- `CFCMSA` reads MSA control registers into a GPR. `MSAIR` uses the dirty helper `mips_dirtyhelper_get_MSAIR`; `MSACSR` reads guest state; other control register numbers produce zero.
- `CTCMSA` writes `MSACSR` when the selected control register is 1, masking the value to `0x1FFFFFF`.
- `MOVE.V` copies one vector register to another.

For the default ELM path, it derives element format and immediate index `n` from `df`, then dispatches by `operation`. Covered cases include `SLDI`, `SPLATI`, `COPY_S.B`, `COPY_S.H`, and the beginning of `COPY_S.W`.

## State and Side Effects

- Vector register state is read through `getWReg` and written through `putWReg`. `putWReg` writes both the MSA register slot and the corresponding floating register low 64-bit view, so these MSA helpers also maintain the shared MIPS FPU/MSA state alias.
- Integer register state is used by scalar-index and ELM copy/control instructions through `getIReg` and `putIReg`. `putIReg` suppresses writes to architectural register zero.
- `mode64` controls GPR type (`Ity_I64` versus `Ity_I32`) and sign/zero extension in `putIReg`, `mkNarrowTo32`, and `mkWidenFrom32`.
- `MSACSR` is read by `get_IR_roundingmode_MSA`, updated by `calculateMSACSR` dirty helpers for FP compare/arithmetic instructions, and directly modified by `CTCMSA`.
- Floating compare and arithmetic instruction helpers model exception/status side effects by calling `calculateMSACSR`, which invokes `mips_dirtyhelper_calculate_MSACSR` with guest state and marks MSACSR plus source vector registers as read effects.
- `CFCMSA MSAIR` uses `mips_dirtyhelper_get_MSAIR` to materialize the implementation/version-like register value.
- Most integer-vector cases are pure IR expressions aside from destination register writes. Divide/modulo operations may depend on VEX IR semantics for exceptional divisors or overflow.

## Dependencies

This chunk depends on local translator helpers defined outside the chunk:

- register access: `getIReg`, `putIReg`, `getWReg`, `putWReg`, `getMSACSR`, `putMSACSR`;
- type adaptation: `mkNarrowTo32`, `mkWidenFrom32`, `narrowTo`, and `mode64`;
- IR construction helpers/macros: `newTemp`, `assign`, `mkexpr`, `mkU8`, `mkU32`, `mkU64`, `binop`, `unop`, `triop`, `qop`, `IRExpr_ITE`, `stmt`;
- MSACSR side-effect helpers: `calculateMSACSR`, `get_IR_roundingmode_MSA`, `mips_dirtyhelper_calculate_MSACSR`, `mips_dirtyhelper_get_MSAIR`;
- VEX IR operations for vector arithmetic, interleaving, packing, floating comparison/arithmetic, conversion, saturation, narrowing, and reinterpretation.

The helpers also rely on instruction enum constants passed to `calculateMSACSR`, such as `FCAFW`, `FCUNW`, `FADDW`, `FMADDW`, `FTQH`, `FMINAW`, `FCORW`, and related D/W variants. Their definitions are outside this chunk.

## Risks and Notable Behaviors

- The chunk begins mid-function at the tail of `msa_3R_10`; the instruction being finished before line 7709 is not fully visible here.
- The chunk ends mid-case inside `msa_ELM` `COPY_S.W`, so the report cannot cover the rest of `COPY_S.W`, `COPY_U`, `INSERT`, or later ELM cases.
- Several operations are manually reconstructed lane-by-lane, especially divide/modulo, dot product, fused FP arithmetic, `VSHF`, and signed copy extraction. These are high-risk for lane-order mistakes and endian assumptions.
- B/H/W vector division and modulus use 32-bit scalar division after sign/zero extension. There is no visible explicit divide-by-zero or signed min/-1 guard in this chunk, so behavior depends on VEX IR operation semantics or external guarantees.
- Some comments/DIP strings appear inconsistent with case names. In `msa_3R_14`, the `ILVR` cases print/comment as `ILVL.*` while using low-lane interleave ops. In `msa_3R_1C`, some H/D naming comments look suspicious, such as `MADD_Q.W` for both df cases and `MADD_Q.W`/`MADDR_Q.W` comments where H/D naming may be intended.
- In `msa_3R_1B`, some D-format cases pass W-format constants to `calculateMSACSR`, such as `FMUL.D` using `FMULW`, `FMIN.D` using `FMINW`, and `FMAX.D` using `FMAXW`. This may be intentional aliasing or a bug; the enum definitions and helper behavior are outside this chunk.
- `SPLAT` in `msa_3R_14` uses the scalar index from a GPR without obvious masking before `GetElem*`; whether out-of-range indices are impossible or tolerated depends on ISA decode rules or VEX op semantics. The immediate `SPLATI` path has bounded `n` by construction.
- `SLD` and `SLDI` have special zero-shift handling for some element widths. Missing or inconsistent zero-shift guards can matter because VEX vector shift semantics may not define shifts by full lane width the same way as the MSA ISA.
- FP absolute min/max implementations are complex boolean expressions over absolute values, NaN masks, and sign-bit reconstruction. They are sensitive to NaN, signed-zero, and tie behavior.
- `putWReg` aliases vector writes into floating-register state, which is required by the surrounding MIPS/MSA model but makes every apparent vector-only write also a floating-state side effect.

## Unresolved Cross-Chunk References

- Lines before 7690 contain the start of the `msa_3R_10` case that this chunk only finishes.
- Lines after 14321 contain the rest of `msa_ELM`, starting inside `COPY_S.W case 1`. The complete signed-copy behavior and all later ELM suboperations must be checked in the next chunk.
- The top-level MSA decoder that calls these helpers is outside this chunk; helper dispatch, MSA feature gating, and how `-1` propagates are not visible here.
- Definitions of MSACSR instruction constants and dirty helper implementations are outside this chunk, so exact exception flag/status semantics are unresolved.
- Exact VEX IR operation semantics for divide-by-zero, signed overflow, saturating Q-format operations, and vector `GetElem` index validity are external to this source range.


### chunk_5cfe26f43e61_0003 lines 14322-21108

# Chunk Research: chunk_5cfe26f43e61_0003

Source: `sources/valgrind/VEX/priv/guest_mips_toIR.c`
Line range: 14322-21108

## Scope and Boundary Context

This chunk starts in the middle of `msa_ELM` and ends in the middle of `disInstr_MIPS_WRK_10`. The visible code covers the tail of MIPS MSA element copy/insert handling, MSA vector/2R/2RF/load/store dispatch, the MSA top-level dispatcher, most of the core SPECIAL/SPECIAL2/SPECIAL3 integer decoders, the primary opcode group `disInstr_MIPS_WRK_00`, and the beginning of COP1/FPU/MSA branch handling in `disInstr_MIPS_WRK_10`.

The chunk depends heavily on helper APIs and macros defined earlier in the file, including `getIReg`, `putIReg`, `getWReg`, `putWReg`, `getFReg`, `putFReg`, `getDReg`, `putDReg`, `getHI`, `putHI`, `getLO`, `putLO`, `newTemp`, `assign`, `stmt`, `load`, `store`, `DIP`, `ILLEGAL_INSTRUCTON`, `LOAD_STORE_PATTERN`, `LOAD_STORE_PATTERN_MSA`, `ALU_PATTERN`, `ALUI_PATTERN`, `SXX_PATTERN`, `dis_branch`, `dis_branch_likely`, `dis_branch_compact`, `dis_instr_branch`, `calculateFCSR`, `calculateMSACSR`, and the IR construction helpers.

## APIs and Functions

### Tail of `msa_ELM`

The visible tail handles MSA element transfer instructions:

- `COPY_U.B/H/W` extracts byte, halfword, or word lanes from an MSA vector register and zero-extends into a GPR. It uses explicit lane extraction through nested `Iop_V128to64`, `Iop_V128HIto64`, `Iop_64to32`, `Iop_64HIto32`, `Iop_32to16`, `Iop_32HIto16`, `Iop_16to8`, and `Iop_16HIto8`.
- `COPY_S.D` and `INSERT.D` are legal only in `mode64`; otherwise they return `-2`.
- `INSERT.B/H/W/D` writes a scalar GPR value into a selected vector lane. For byte/half/word, it splits the destination vector into two 64-bit halves, constructs a shifted lane mask, clears the old lane, ORs in the new lane value, and reassembles with `Iop_64HLtoV128`.
- `INSVE.B/H/W/D` inserts lane 0 of source vector `ws` into selected lane `n` of destination vector `wd`. It materializes every lane into temporary scalars, substitutes one lane, and reconstructs the full V128 value.

### `msa_VEC(UInt cins, UChar wd, UChar ws)`

Decodes MSA VEC operations selected by `(cins & 0x03E00000) >> 21`, with `wt` from bits 20:16. It implements:

- `AND.V`, `OR.V`, `NOR.V`, `XOR.V`.
- `BMNZ.V`, `BMZ.V`, `BSEL.V`, each blending `wd`, `ws`, and `wt` with bitwise masks.

All successful paths write `wd` and return `0`; unknown operations return `-1`.

### `msa_2R(UInt cins, UChar wd, UChar ws)`

Decodes MSA two-register integer/vector operations. It asserts the 2R encoding bit with `vassert((cins & 0x00200000) == 0)`, extracts `operation`, `df`, and selects scalar type from `mode64`.

Implemented operations:

- `FILL.B/H/W/D`: splats a GPR scalar element into all vector lanes. `FILL.D` requires `mode64`; otherwise returns `-2`.
- `PCNT.B/H/W/D`: per-lane population counts. Byte count uses `Iop_Cnt8x16`; wider counts sum byte counts with masks and shifts.
- `NLOC.B/H/W/D`: count leading ones. Byte/half/word use `Iop_Cls*`; doubleword is implemented as `NotV128` then `Clz64x2`.
- `NLZC.B/H/W/D`: count leading zeroes with `Iop_Clz*`.

### `msa_2RF(UInt cins, UChar wd, UChar ws)`

Decodes MSA two-register floating-point operations. It extracts `operation`, `df`, and also aliases `wt` from bits 20:16 for CSR calculation calls.

Implemented operations:

- `FCLASS.W/D`: classifies FP lanes into MSA class bitmasks using exponent, sign, quiet/signaling NaN bit, and fraction masks.
- `FTRUNC_S.W/D`, `FTRUNC_U.W/D`: truncate FP to signed/unsigned integer lanes with round-to-zero and update MSACSR.
- `FSQRT.W/D`, `FRSQRT.W/D`, `FRCP.W/D`: square root and reciprocal estimate operations, using MSA rounding where applicable.
- `FRINT.W/D`: rounds FP lanes to integral FP values while preserving large finite values and handling NaNs specially.
- `FLOG2.W/D`: log2 operations.
- `FEXUPL.W/D`, `FEXUPR.W/D`: widen upper/lower half lanes from half/single to wider FP formats.
- `FFQL.W/D`, `FFQR.W/D`: fixed-point fractional conversion from left/right half lanes to FP with scaling division.
- `FTINT_S.W/D`, `FTINT_U.W/D`: FP to integer conversion using current MSA rounding mode.
- `FFINT_S.W/D`, `FFINT_U.W/D`: integer to FP conversion.

Most cases call `calculateMSACSR` before producing the vector result.

### `msa_MI10_load` and `msa_MI10_store`

Decode MSA MI10 vector loads/stores:

- `LD.B/H/W/D` and `ST.B/H/W/D`.
- Immediate `i10` is scaled by element width before address calculation.
- Little-endian builds load/store the V128 value directly.
- Big-endian builds reverse bytes within 16/32/64-bit lanes for H/W/D forms via `Iop_Reverse8sIn16_x8`, `Iop_Reverse8sIn32_x4`, and `Iop_Reverse8sIn64_x2`.

### `disMSAInstr_MIPS_WRK(UInt cins)`

Top-level MSA instruction dispatcher. It asserts `has_msa` and opcode prefix `0x78000000`, derives `minor_opcode`, `wd`, and `ws`, then dispatches to MSA helper families:

- I8, I5, BIT, 3R, ELM helpers from earlier chunks.
- `minor_opcode == 0x1E` selects `msa_VEC`, `msa_2R`, or `msa_2RF` based on encoding bits.
- `minor_opcode == 0x20` and `0x24` dispatch MI10 load/store.

Returns propagated helper status (`0`, `-1`, or `-2`).

### `disInstr_MIPS_WRK_Special`

Decodes opcode SPECIAL instructions by `function`. It handles:

- 32-bit shifts and rotates: `SLL`, `SRL/ROTR`, `SRA`, `SLLV`, `SRLV/ROTRV`, `SRAV`.
- MIPS R6 address-generation instructions: `LSA`, `DLSA`.
- Control transfer: `JR`, `JALR`, `SYSCALL`, `BREAK`, `SYNC`.
- Conditional moves: `MOVCI`, `MOVZ`, `MOVN`.
- HI/LO transfer and count operations: `MFHI`, `MTHI`, `MFLO`, `MTLO`, with DSP delegation and R6 `CLZ/CLO/DCLZ/DCLO` encodings.
- Multiply/divide families: `MULT/MULTU`, R6 `MUL/MUH/MULU/MUHU`, `DIV/DIVU/MOD/MODU`, MIPS64 `DMULT/DMULTU/DDIV/DDIVU`, and R6 `DMUL/DMUH/DMULU/DMUHU/DMOD/DMODU`.
- Arithmetic/logical/comparison: `ADD`, `ADDU`, `SUB`, `SUBU`, `AND`, `OR`, `XOR`, `NOR`, `SLT`, `SLTU`, `DADD`, `DADDU`, `DSUB`, `DSUBU`.
- Trap-on-compare: `TGE`, `TGEU`, `TLT`, `TLTU`, `TEQ`, `TNE`, mapping special trap codes 6 and 7 to `Ijk_SigFPE_IntOvf` and `Ijk_SigFPE_IntDiv`, otherwise `Ijk_SigTRAP`.
- R6 conditional zero selects: `SELEQZ`, `SELNEZ`.
- Doubleword shift encodings are delegated to `dis_instr_shrt(cins)`.

Overflowing integer add/sub emits `IRStmt_Exit` to `guest_PC_curr_instr + 4` with `OFFB_PC`.

### `disInstr_MIPS_WRK_Special2`

Decodes SPECIAL2 instructions:

- Cavium-specific encodings are delegated to `dis_instr_CVM` only when `VEX_MIPS_COMP_ID(...) == VEX_PRID_COMP_CAVIUM`.
- `MUL`, `MADD`, `MADDU`, `MSUB`, `MSUBU`, including HI/LO accumulation and DSP delegation for accumulator numbers 1-3 where applicable.
- Netlogic-specific `dmul`, `ldaddw`, `ldaddd`, `swapw`, `swapd`.
- Count operations `CLZ`, `CLO`, `DCLZ`, `DCLO`.

### `disInstr_MIPS_WRK_Special3`

Decodes SPECIAL3 instructions:

- MIPS64r2 bitfield extraction/insertion: `DEXTM`, `DEXTU`, `DINSM`, `DINSU`, `DINS`, `DEXT`.
- Word bitfield operations: `INS`, `EXT`.
- Byte/halfword shuffle operations: `DBSHFL` subcases `DSBH`, `DSHD`, R6 `DALIGN`, R6 `DBITSWAP`; `BSHFL` subcases R6 `BITSWAP`, `WSBH`, `SEB`, `SEH`, R6 `ALIGN`.
- `RDHWR`, including direct `ULR` read for hardware register 29 and dirty helper `mips_dirtyhelper_rdhwr` for supported registers.
- DSP and DSP2 encodings are delegated to `disDSPInstr_MIPS_WRK` when feature flags allow them.
- MIPS R6 `PREF` is ignored.
- Load-linked/store-conditional forms: `LL`, `SC`, `LLD`, `SCD`. These maintain LL state through `putLLaddr`, `putLLdata`, `getLLaddr`, `getLLdata`, invalidate `LLaddr` before CAS, and set the result GPR to success/failure.

### `disInstr_MIPS_WRK_00`

Decodes primary opcode group `opcode & 0x0F`:

- `0x00`: delegates SPECIAL.
- `0x01`: REGIMM group including `BLTZ/BGEZ`, likely forms, link forms, R6 `DAHI/DATI`, immediate traps `TGEI/TGEIU/TLTI/TLTIU/TEQI/TNEI`, DSP `BPOSGE32`, and ignored `SYNCI`.
- `J`, `JAL`.
- `BEQ/B`, `BNE`.
- `BLEZ` plus R6 compact branches `BLEZALC/BGEZALC/BGEUC`.
- `BGTZ` plus R6 compact branches `BGTZALC/BLTZALC/BLTUC`.
- Host-compile-time split for opcode `0x08`: pre-R6 `ADDI` or R6 compact branch group `BEQZALC/BEQC/BOVC`.
- `ADDIU`, `SLTI`, `SLTIU`, `ANDI`, `ORI`, `XORI`, `LUI`, and R6 `AUI`.

Branch paths use `dis_branch`, `dis_branch_likely`, `dis_branch_compact`, or `dis_instr_branch` depending on mode and encoding.

### Beginning of `disInstr_MIPS_WRK_10`

The visible part begins COP1/FP decoding:

- COP1 high-word moves `MFHC1` and `MTHC1`, gated by MIPS32R2 or R6.
- FPU condition-code branches `BC1T`, `BC1F`, `BC1TL`, `BC1FL`.
- MSA vector branch aliases under COP1 encoding: `BNZ.B/H/W/D`, `BNZ.V`, `BZ.B/H/W/D`, `BZ.V`.
- R6 `BC1EQZ` and `BC1NEZ`.
- Start of R6 floating comparison result instructions for double and single formats, `cmp.cond.d` and `cmp.cond.s`. The visible comparison cases build all-ones or zero FP bit patterns in `fd`, call `calculateFCSR`, and reject unsupported comparisons on non-R6.

The function continues past the chunk boundary.

## Control Flow

The dominant pattern is nested decode switches:

- MSA helpers switch on operation fields and data format (`df`), returning `-1` for unknown encodings and `-2` for illegal but recognized instructions.
- Top-level MSA dispatch selects helper families by `minor_opcode`.
- SPECIAL, SPECIAL2, SPECIAL3, and primary opcode decoders switch on function/opcode fields, frequently delegating extension-specific instructions to DSP or Cavium decoders.
- Branch and jump instructions either set `*lastn` directly for the next PC or call branch helpers that populate `bstmt`/`dres`.
- Traps and exceptions are represented as `IRStmt_Exit` or jump helpers with `Ijk_*` jump kinds.
- LL/SC paths use a guarded `mips_next_insn_if` fast-failure branch before emitting CAS.

Feature gating is pervasive. `VEX_MIPS_CPU_HAS_MIPSR6`, `VEX_MIPS_CPU_HAS_MIPS32R2`, `VEX_MIPS_PROC_DSP`, `VEX_MIPS_PROC_DSP2`, `has_msa`, component IDs, `mode64`, `fp_mode64`, and compile-time endian/ISA macros all affect the decoded operation or legality.

## State and Side Effects

The chunk writes several architectural state areas:

- GPRs through `putIReg`, with `mode64` determining sign/zero extension and truncation behavior.
- MSA vector registers through `putWReg`.
- FPU scalar/double registers through `putFReg`/`putDReg`.
- HI/LO through `putHI`/`putLO`.
- FCSR and MSACSR indirectly through `calculateFCSR` and `calculateMSACSR`.
- LL/SC reservation state through `putLLaddr` and `putLLdata`.
- PC/dispatcher state through `*lastn`, `putPC`, `dres->jk_StopHere`, `dres->whatNext`, and branch helper calls.
- Memory through vector loads/stores, Netlogic atomic-like load-add/swap instructions, and LL/SC CAS.

Most local IR state is temporary SSA-like IR (`IRTemp`) built with `newTemp`, `assign`, and expression constructors. The decoders assume helper macros keep MIPS register zero semantics and address calculations consistent.

## Dependencies

Key dependencies visible or implied in this chunk:

- VEX IR operators for scalar, vector, FP, memory, CAS, dirty helpers, and control-flow exits.
- Earlier helper definitions for register access, sign/zero extension, rounding mode selection, CSR updates, branch construction, and MIPS field extraction.
- Later top-level dispatch that calls `disInstr_MIPS_WRK_00` and `disInstr_MIPS_WRK_10`.
- External DSP decoder `disDSPInstr_MIPS_WRK`.
- Cavium and Netlogic extension helpers/encodings.
- Architecture feature bits in `VexArchInfo->hwcaps`.
- Global translator flags/state such as `mode64`, `fp_mode64`, `has_msa`, `guest_PC_curr_instr`, `MIPS_IEND`, `LLADDR_INVALID`, and guest-state offsets like `OFFB_PC`.

## Risks and Oddities

- The chunk begins mid-`msa_ELM`, so legality checks for lane indices and surrounding decode fields are not fully visible here.
- Several `DIP` strings appear inconsistent with comments or operands, for example `FILL.D` prints `FILL.W`, some `INSVE.H/W/D` comments mention `r%d[0]` while the source is a vector register, `NLZC.B` prints `NLZC.W`, `DSUBU` prints `dsub`, and `SCD` prints `sdc`.
- `FRINT.W/D` and several `msa_2RF` cases call `calculateMSACSR(ws, wt, ...)` even though this is a two-register instruction; `wt` is extracted from the same bits as `df`/source-related fields and may be intentional for exception bookkeeping, but it is a cross-check point.
- Integer overflow detection for `SUB`/`DSUB` uses multiplication by `-1` rather than a direct negation/sub expression. This can be harder to audit for edge cases such as minimum signed values.
- R6 opcode `0x08` in `disInstr_MIPS_WRK_00` is selected by host compile-time `__mips_isa_rev` macros, not only guest `archinfo->hwcaps`; this may make translation behavior depend on build host configuration.
- `mode64` paths often perform 32-bit operations and then sign-extend or zero-extend. Correctness depends on consistent use of `mkWidenFrom32`, `mkNarrowTo32`, and the selected signedness flag.
- MSA load/store endianness is compile-time selected by `_MIPSEL`/`_MIPSEB`; if VEX is cross-built or supports guest endianness independent of host defines, this pattern needs broader review elsewhere.
- LL/SC invalidates the reservation before CAS and uses `mips_next_insn_if` on address mismatch. Correctness depends on the helper’s control-flow semantics and on CAS old-value comparison matching guest LL data width.
- Many extension paths return `-2` for unsupported legal encodings and `-1` for decode failures; callers must preserve the distinction.
- `RDHWR` uses an unsafe dirty helper for selected registers, so helper purity, side effects, and guest-visible state must match VEX dirty-call expectations.

## Unresolved Cross-Chunk References

- Full `msa_ELM` setup, extraction of `df`, `n`, and surrounding validation is before this chunk.
- Definitions of helper macros and functions used throughout are before this chunk.
- The rest of `disInstr_MIPS_WRK_10` after `cmp.cond.s` continues beyond line 21108 and is needed to complete COP1/FPU behavior.
- The main top-level `disInstr_MIPS_WRK` dispatcher that invokes these group decoders is later in the file.
- DSP and Cavium behavior is delegated out of this visible code and requires other sections/files for full semantics.


### chunk_16bfbd2b76f8_0004 lines 21109-25100

# Chunk Research: chunk_16bfbd2b76f8_0004

Source: `sources/valgrind/VEX/priv/guest_mips_toIR.c`
Line range: 21109-25100

## Scope

This chunk covers the final third of the MIPS-to-VEX IR translator. It starts in the middle of `disInstr_MIPS_WRK_10()` inside the COP1 floating-point decoder, continues through COP1X and primary-opcode branch/load/store handling, contains all of `disInstr_MIPS_WRK_20()`, all of `disInstr_MIPS_WRK_30()`, the central `disInstr_MIPS_WRK()` dispatcher, and the public `disInstr_MIPS()` entry point.

The code emits VEX IR for MIPS32/MIPS64 instructions by decoding fields from `cins`, building `IRExpr` and `IRStmt` nodes, updating guest registers/FCSR/PC, and returning `DisResult` control-flow metadata. The chunk is executable translator code, not target runtime code.

## APIs

Visible functions and entry points:

- `disInstr_MIPS_WRK_20(UInt cins)` at lines 23462-24199 decodes primary opcodes whose high primary-opcode bits select the `0x20` group. It handles byte/halfword/word loads and stores plus unaligned word/doubleword store patterns.
- `disInstr_MIPS_WRK_30(UInt cins, const VexArchInfo* archinfo, const VexAbiInfo* abiinfo, DisResult* dres, IRStmt** bstmt)` at lines 24201-24735 decodes LL/SC, FPU load/store, Cavium bit branches, MIPS R6 compact jumps/branches, PC-relative R6 loads/adds, and 64-bit load/store forms.
- `disInstr_MIPS_WRK(Long delta64, const VexArchInfo* archinfo, const VexAbiInfo* abiinfo, Bool sigill_diag)` at lines 24737-25055 is the central per-instruction worker. It fetches the instruction, detects delay-slot context, recognizes Valgrind special-instruction preambles, dispatches to `disInstr_MIPS_WRK_00/10/20/30`, handles decode failure, emits delayed branch/jump PC updates, and optionally recursively decodes a delay-slot instruction.
- `disInstr_MIPS(IRSB* irsb_IN, const UChar* guest_code_IN, Long delta, Addr guest_IP, VexArch guest_arch, const VexArchInfo* archinfo, const VexAbiInfo* abiinfo, VexEndness host_endness_IN, Bool sigill_diag_IN)` at lines 25063-25096 is the exported decoder entry. It initializes file-scope decoder globals and calls `disInstr_MIPS_WRK()`.

The chunk also finishes these visible decoder arms inside `disInstr_MIPS_WRK_10()`:

- COP1 arithmetic, moves, conversions, comparisons, and MIPS R6 floating-point instructions such as `SQRT`, `ABS`, `MUL`, `DIV`, `SUB`, `ADD`, `MOV`, `NEG`, `ROUND/TRUNC/FLOOR/CEIL`, `CVT.*`, `RECIP`, `RSQRT`, `MADD/MSUBF`, `MAX/MIN/MAXA/MINA`, `RINT`, `SEL/SELEQZ/SELNEZ`, and `CLASS` at lines 21124-22854.
- COP1X indexed FPU loads/stores and multiply-add/subtract variants at lines 22860-23057.
- Branch-likely, compact branch, R6 `DAUI`, MSA dispatch, and `Special2/Special3` delegation at lines 23059-23457.

Major helper APIs used from earlier chunks include `get_opcode`, `get_rs`, `get_rt`, `get_rd`, `get_ft`, `get_function`, `get_imm`, `get_instr_index`, `getIReg`, `putIReg`, `getFReg`, `putFReg`, `getDReg`, `putDReg`, `getFCSR`, `putFCSR`, `get_IR_roundingmode`, `calculateFCSR`, `dis_branch`, `dis_branch_likely`, `dis_branch_compact`, `mips_next_insn_if`, `load`, `store`, `stmt`, `newTemp`, and the VEX IR constructors `unop`, `binop`, `triop`, `qop`, and `IRExpr_ITE`.

## Control Flow

The tail of `disInstr_MIPS_WRK_10()` is a nested primary-opcode decoder. Within the COP1 path, it first lets already-decoded comparison instructions succeed only on MIPS R6-capable targets, then switches on the floating-point `function` field. Each case validates `fmt`, emits a diagnostic `DIP`, builds IR, writes FPR/FCSR state, and either `break`s on success, calls `ILLEGAL_INSTRUCTON` for architecturally invalid combinations, or returns `-1` when the encoding is not handled by this arm. The default COP1 case delegates conditional comparisons through `dis_instr_CCondFmt(cins)` before failing.

COP1X control flow at lines 22860-23057 switches on `function`. Indexed FPU memory operations compute an address from `rs + rt`, optionally align it for unaligned doubleword operations, then load or store `F32/F64` values. COP1X arithmetic uses the old MIPS fused-style encodings but emits separate `Mul` then `Add/Sub` IR operations for `MADD/MSUB/NMADD/NMSUB`.

The remainder of `disInstr_MIPS_WRK_10()` decodes branch-likely and MIPS R6 compact branch encodings. Legacy branch-likely forms call `dis_branch_likely()` and store the returned target in `*lastn`; compact R6 forms call `dis_branch_compact()` immediately, set `dres`, and have no delay slot. Several encodings are conditional on host compile-time `__mips_isa_rev` blocks, so the compiled translator includes either legacy `DADDI` or R6 `BNEZALC/BNEC/BNVC` behavior for opcode `0x08`.

`disInstr_MIPS_WRK_20()` is a straight `switch (opcode & 0x0F)` for memory operations. Simple aligned loads/stores use `LOAD_STORE_PATTERN`; unaligned `LWL/LWR` and byte-sliced stores (`SWL`, `SWR`, `SDL`, `SDR`) branch on `mode64` and compile-time `_MIPSEL/_MIPSEB` to produce endian-specific address masks, shifts, and byte stores.

`disInstr_MIPS_WRK_30()` decodes the `0x30` group. LL/SC and LLD/SCD either emit direct `IRStmt_LLSC` operations or use a fallback compare-and-swap sequence depending on `abiinfo->guest__use_fallback_LLSC`. Cavium-specific `BBIT*` instructions are selected by `VEX_MIPS_COMP_ID(archinfo->hwcaps)`. MIPS R6 compact branches and jumps update `putPC()`/`dres` directly or emit conditional `IRStmt_Exit` to branch targets while falling through to `PC + 4`.

`disInstr_MIPS_WRK()` controls whole-instruction translation. It fetches `cins`, detects whether the current instruction is a delay slot by looking at the previous instruction and static `lastn/bstmt`, rejects branches or jumps inside a delay slot with `Ijk_SigILL`, recognizes Valgrind special preambles, dispatches by `opcode & 0x30`, and funnels decode failures through `decode_failure`. On success it emits pending branch/jump effects for delay slots, optionally recursively decodes one delay-slot instruction after a branch/jump, and stops a block if the next instruction would be a branch at the max-instruction boundary.

## State

The chunk reads and mutates guest architectural state through helper functions rather than direct structures:

- GPR state via `getIReg()` and `putIReg()`, including link register `$31`, zero register writes, load results, and LL/SC success flags.
- FPR state via `getFReg()/putFReg()` for single-precision representations and `getDReg()/putDReg()` for double-precision or raw 64-bit payloads reinterpreted as `F64`.
- FCSR through `getFCSR()`, `putFCSR()`, and `calculateFCSR()`. Conditional FP moves read condition-code bits at FCSR bit 23 for `cc == 0` or bit `24 + cc` for other condition codes.
- PC and block exit state through `putPC()`, `DisResult.whatNext`, `DisResult.jk_StopHere`, `IRStmt_Exit`, and helper jumps such as `jmp_lit32/jmp_lit64`.
- LL/SC fallback state through `putLLaddr()`, `getLLaddr()`, `putLLdata()`, `getLLdata()`, and `LLADDR_INVALID`.

Important translator-global state is initialized by `disInstr_MIPS()` at lines 25077-25090: `mode64`, `fp_mode64`, `fp_mode64_fre`, `has_msa`, `guest_code`, `irsb`, `host_endness`, and `guest_PC_curr_instr`. `disInstr_MIPS_WRK()` also uses static `IRExpr *lastn` and static `IRStmt *bstmt` to carry pending delayed jump/branch state across recursive delay-slot decoding.

The FPU paths are heavily dependent on `fp_mode64`. In 64-bit FPR mode, single-precision values are often stored widened or reinterpreted inside 64-bit FPR slots; in 32-bit FPR mode some double operations touch adjacent FPRs or are illegal. `mode64` separately controls GPR width, integer comparison width, address width, PC constants, and whether MIPS64-only operations are legal.

## Dependencies

This chunk depends on earlier file definitions for macros and helpers:

- `LOAD_STORE_PATTERN`, `LWX_SWX_PATTERN`, `LWX_SWX_PATTERN64`, and `LWX_SWX_PATTERN64_1` compute sign-extended effective addresses and aligned base addresses.
- `ILLEGAL_INSTRUCTON` writes `PC + 4`, sets `Ijk_SigILL`, and stops the block.
- `LLADDR_INVALID`, LL/SC accessors, branch helpers, field extractors, FPR/GPR accessors, and rounding/FCSR helpers are defined before this chunk.
- MSA, Special2, and Special3 decoding is delegated to `disMSAInstr_MIPS_WRK()`, `disInstr_MIPS_WRK_Special2()`, and `disInstr_MIPS_WRK_Special3()`, whose implementations are outside this range.
- VEX IR APIs and guest state layouts supply `IRTemp`, `IRExpr`, `IRStmt`, `Iop_*`, `Ijk_*`, `IRConst_*`, `VexGuestMIPS32State`, `VexGuestMIPS64State`, `IRSB`, `DisResult`, `VexArchInfo`, and `VexAbiInfo`.
- Architecture feature tests use `VEX_MIPS_CPU_HAS_MIPSR6`, `VEX_MIPS_CPU_HAS_MIPS32R2`, `VEX_MIPS_CPU_ISA_M32R6`, `VEX_MIPS_PROC_MSA`, `VEX_MIPS_COMP_ID`, `VEX_PRID_COMP_CAVIUM`, and `VEX_PRID_COMP_BROADCOM`.
- Compile-time platform macros `_MIPSEL`, `_MIPSEB`, `VGP_mips32_linux`, `VGP_mips64_linux`, `__mips__`, and `__mips_isa_rev` select emitted translator code and PC initialization.

## Risks And Edge Cases

- The chunk starts mid-COP1 comparison handling, so the setup of `fmt`, `function`, `tf`, `fd/fs/ft`, `comparison`, and the surrounding `disInstr_MIPS_WRK_10()` function signature are in the previous chunk.
- Several MIPS R6 opcodes are accepted only behind `VEX_MIPS_CPU_HAS_MIPSR6(archinfo->hwcaps)`, but some non-R6-looking subcases share opcode slots with R6 compact branches. Incorrect feature bits can turn a valid instruction into `SigILL` or allow a wrong compact-branch interpretation.
- `ILLEGAL_INSTRUCTON` always emits a 32-bit `putPC(mkU32(...))` even though this chunk calls it from MIPS64 paths. The macro is outside this chunk, but its use here is broad and should be checked against surrounding translator assumptions.
- Floating-point single/double register handling is subtle. Many single-precision operations in 64-bit FPR mode widen/reinterpret values through `F64`, while 32-bit FPR mode sometimes uses adjacent registers. Mistakes can corrupt high halves, lose NaN payload bits, or mishandle odd FPR numbers.
- Some visible code appears suspicious and needs whole-file or test confirmation: `TRUNC.W.D` in the `fp_mode64` branch uses `getFReg(fs)` with `Iop_F64toI32S` where neighboring branches use `getDReg(fs)`, and RINT's `calculateFCSR` operation labels look swapped between `.d` and `.s`.
- Unaligned load/store translation is endian-specific and manually byte-positioned. The `SDL/SDR/SWL/SWR/LWL/LWR/LDL/LDR` paths combine compile-time endianness, address masking, register byte extraction, shifts, and partial memory updates, making them high-risk for off-by-one byte placement bugs.
- The LL/SC fallback path mutates the target register before issuing `mips_next_insn_if()` and CAS logic. Correctness depends on the IR conditional exit semantics preserving the original flow and on `getLLdata()` still representing the expected memory value.
- `disInstr_MIPS_WRK()` keeps delay-slot targets in static locals. That is convenient for recursive decode, but it relies on all early exits clearing `lastn`/`bstmt` where needed and on the decoder not being re-entered concurrently with shared static state.
- `disInstr_MIPS_WRK()` sets `dres.len = 4` at `decode_success` even after some special preamble paths set `dres.len = 20`; those paths jump to `decode_success`, so the final length semantics should be verified in the merged analysis.
- The `PCREL` case has code after a sequence of `break`/`return` branches that appears only reachable for a Broadcom `RDHWR` fallback in the same `case 0x0B`. Its placement is unusual and should be checked against the full opcode decode design.

## Unresolved Cross-Chunk References

- The beginning of `disInstr_MIPS_WRK_10()` and most earlier primary-opcode groups are before line 21109.
- Helper definitions for register access, FCSR calculation, branch target construction, MSA decode, `Special2`, `Special3`, and floating-point comparison decode are outside this chunk.
- The definitions and invariants of global variables such as `mode64`, `fp_mode64`, `fp_mode64_fre`, `has_msa`, `guest_PC_curr_instr`, `guest_code`, `irsb`, and `host_endness` are outside or only partly visible.
- The top-level Valgrind/VEX contract for `DisResult.len`, `Ijk_*` jump kinds, delay-slot recursion, and special preamble handling must be confirmed from other architecture backends or earlier comments in this file.
- Tests or consumers that exercise edge cases for R6 compact branches, Cavium `BBIT*`, FPU FCSR exceptions, LL/SC fallback, and endian-specific unaligned memory operations are not visible in this chunk.

