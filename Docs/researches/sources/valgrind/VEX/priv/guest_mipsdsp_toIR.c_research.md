# Research: sources/valgrind/VEX/priv/guest_mipsdsp_toIR.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ea01f8ef171f_0001: lines 1-6239
- chunk_f6e3c09707ed_0002: lines 6240-9680

## Synthesized Findings

### chunk_ea01f8ef171f_0001 lines 1-6239

# Chunk Research: chunk_ea01f8ef171f_0001

Source path: `sources/valgrind/VEX/priv/guest_mipsdsp_toIR.c`  
Line range: 1-6239

## Scope

This chunk covers the beginning and most of the body of Valgrind VEX's MIPS32 DSP ASE translator. It defines local state-writing helpers for `DSPControl` and DSP accumulators, then implements a set of static decoder/IR-emitter functions for opcode families under MIPS `SPECIAL`, `SPECIAL2`, and `SPECIAL3`.

The chunk ends inside `disDSPInstr_MIPS_WRK_Special3_SHLL_QB()` while building the `SHRAV_R.QB` case. The remaining byte rounded arithmetic shift case, halfword/word shift cases, multiply-accumulate DSP families, the local `SPECIAL3` dispatcher, and the exported `disDSPInstr_MIPS_WRK()` entry point continue outside this chunk.

## APIs And Entry Points

- `putDSPControl(IRExpr *e)` writes a 32-bit VEX IR expression directly to `VexGuestMIPS32State.guest_DSPControl`. Callers are responsible for masking/merging individual fields before calling it. It asserts `!mode64`.
- `putAcc(UInt acNo, IRExpr *e)` writes an `Ity_I64` expression to DSP accumulator `ac0` through `ac3`. For `ac0`, it also mirrors low/high halves into architectural `LO` and `HI` with `putLO()` and `putHI()` to preserve compatibility with non-DSP MIPS multiply/divide state. It asserts MIPS32 mode, a valid accumulator index, and an `Ity_I64` value.
- `disDSPInstr_MIPS_WRK_Special(UInt cins)` decodes DSP-related `SPECIAL` function values for accumulator moves and plain multiplies: `MFHI`, `MTHI`, `MFLO`, `MTLO`, `MULT`, and `MULTU`.
- `disDSPInstr_MIPS_WRK_Special2(UInt cins)` decodes accumulator multiply-add/subtract operations: `MADD`, `MADDU`, `MSUB`, and `MSUBU`.
- `disDSPInstr_MIPS_WRK_Special3_ABSQ_SPH(UInt cins)` decodes the `SPECIAL3` subfamily selected later by function `0x12`: byte/halfword/word absolute-value-with-saturation, replicate, precision expand/extract, and bit reversal operations.
- `disDSPInstr_MIPS_WRK_Special3_EXTR_W(UInt cins)` decodes `SPECIAL3` extraction, insertion-position, DSPControl, and accumulator shift operations selected later by function `0x38`.
- `disDSPInstr_MIPS_WRK_Special3_LX(UInt cins)` decodes indexed loads selected later by function `0x0A`: `LWX`, `LHX`, and `LBUX`.
- `disDSPInstr_MIPS_WRK_Special3_INSV(UInt cins)` decodes `INSV`, which inserts a field from one GPR into another using `DSPControl.pos` and `DSPControl.scount`.
- `disDSPInstr_MIPS_WRK_Special3_ADDU_QB(UInt cins)` decodes a broad packed byte/halfword/word arithmetic and multiply group selected later by function `0x10`.
- `disDSPInstr_MIPS_WRK_Special3_CMPU_EQ_QB(UInt cins)` decodes compare, pick, pack, precr, and compare-with-result groups selected later by function `0x11`.
- `disDSPInstr_MIPS_WRK_Special3_SHLL_QB(UInt cins)` begins the shift group selected later by function `0x13`; this chunk includes byte shift cases up to the first part of `SHRAV_R.QB`.

Every decoder returns `0` for a handled case and `-1` from `default` where a subcase is not recognized. The first two functions do not have explicit `default` branches in this chunk and therefore fall through to `return 0` even when no listed `function` case matched; the outer dispatch behavior is outside this chunk.

## Decode Inputs And Shared Helpers

The decoders parse `cins` with inline field extractors from `mips_defs.h`:

- `get_rs`, `get_rt`, `get_rd`, `get_sa`, and `get_function` read standard MIPS fields.
- `get_acNo` and `get_acNo_mfhilo` select DSP accumulator numbers from instruction-specific bit positions.
- `get_rddspMask`, `get_wrdspMask`, `get_shift`, and `get_dspImm` read DSP-specific masks/immediates.

IR construction depends on VEX helper APIs declared in `mips_defs.h` and implemented mainly by `guest_mips_toIR.c`:

- `getIReg` and `putIReg` read/write MIPS GPR state, with `putIReg(0, ...)` suppressed by the common helper.
- `getAcc`, `accumulatorGuestRegOffset`, `putLO`, and `putHI` access DSP accumulator and legacy HI/LO state.
- `getDSPControl` reads the DSP control register.
- `newTemp`, `assign`, `stmt`, `load`, `mkexpr`, `mkU*`, `unop`, `binop`, and `IRExpr_ITE` build VEX IR.
- `DIP` emits trace disassembly when frontend tracing is enabled.

All covered instruction cases assert `!mode64`. This file is therefore translating MIPS32 DSP ASE semantics only, even though it includes both MIPS32 and MIPS64 guest state headers.

## Control Flow

The code is table-like but implemented as nested C `switch` statements:

1. A caller outside this chunk selects the broad opcode group and calls one of these static functions.
2. Each function extracts register/immediate/subfunction fields once near the top.
3. A `switch` on `function` or `sa` selects a single instruction semantic case.
4. The case allocates typed VEX temporaries, computes per-lane or scalar values, emits guest-state writes, and breaks.
5. A known case returns `0`; most unknown subcases return `-1`.

Within individual cases, state updates are emitted immediately with `putIReg`, `putAcc`, `putDSPControl`, or `load`/`putIReg` for indexed loads. Saturating instructions usually compute a predicate in `Ity_I1` or an integer flag temp, update `DSPControl` conditionally through `IRExpr_ITE`, then write the saturated result to a destination GPR or accumulator.

The chunk contains no explicit branch, PC, or block-ending control-flow IR. These are straight-line instruction translations. Memory control flow is limited to the indexed load cases, which emit endian-aware VEX `IRExpr_Load` through the shared `load()` helper.

## State Effects

The visible architectural state touched by this chunk is:

- GPRs: most packed arithmetic, compare, pack, replicate, shift, extract, load, and bit-manipulation cases write `rd`, `rt`, or a decoded destination with `putIReg`.
- DSP accumulators: accumulator move/multiply and extraction/shift operations read and write `ac0` through `ac3` through `getAcc`/`putAcc`.
- HI/LO: any write to `ac0` through `putAcc` also writes legacy `LO` and `HI`.
- `DSPControl`: saturation, carry, comparison, extraction-position, EFI, ccond, and outflag state are updated with explicit masks.
- Memory: `LWX`, `LHX`, and `LBUX` compute `GPR[rt] + GPR[rs]`, then load 32-bit, signed 16-bit, or unsigned 8-bit values into `rd`.

Important `DSPControl` field usage visible here:

- Bits 5:0 are treated as `pos` for extraction/insertion operations.
- Bits 12:7 are treated as `scount`.
- Bit 13 is the carry field used by `ADDSC` and `ADDWC`.
- Bit 14 is EFI, set/cleared by extraction instructions and exposed by `RDDSP`/`WRDSP`.
- Bits 23:16 are saturation/outflag bits. Different cases OR in masks such as `0x00100000`, `0x00200000`, `0x00400000`, or `0x00800000`.
- Bits 31:24 are comparison condition bits used by `CMP*` and `PICK*` instructions.

`RDDSP` builds a destination GPR from selected DSPControl fields according to `rddsp_mask`. `WRDSP` selectively merges fields from a source GPR into `DSPControl`, with masks that preserve reserved bits and, in the all-fields path, preserve bits 15 and 6 plus high ccond restrictions in MIPS32 mode.

## Instruction Families Covered

`SPECIAL` and `SPECIAL2`:

- `MFHI`/`MFLO` move accumulator high/low halves to GPRs.
- `MTHI`/`MTLO` replace one half of a selected accumulator from a GPR while preserving the other half.
- `MULT`/`MULTU` compute signed/unsigned 32x32-to-64 products into an accumulator.
- `MADD`/`MADDU` and `MSUB`/`MSUBU` add or subtract signed/unsigned products from an accumulator.

`SPECIAL3_ABSQ_SPH`:

- `ABSQ_S.QB`, `ABSQ_S.PH`, and `ABSQ_S.W` compute signed absolute values with saturation for the minimum negative lane value and set a DSPControl outflag on saturation.
- `REPL.QB`, `REPLV.QB`, `REPL.PH`, and `REPLV.PH` replicate immediates or low register lanes across byte/halfword lanes.
- `PRECEQU.*`, `PRECEU.*`, and `PRECEQ.*` rearrange and widen selected byte/halfword lanes.
- `BITREV` reverses bits through a sequence of mask/shift swaps and emits the reversed word.

`SPECIAL3_EXTR_W`:

- `EXTR.W` and `EXTRV.W` arithmetic-shift an accumulator to word size, check whether discarded/sign-extension bits indicate overflow, and set outflag bit `0x00800000`.
- `EXTR_R.W`/`EXTRV_R.W` add a rounding bit before extraction and perform the same overflow checks.
- `EXTR_RS.W`/`EXTRV_RS.W` round and saturate to signed word bounds.
- `EXTR_S.H`/`EXTRV_S.H` extract/saturate to signed halfword.
- `EXTP`/`EXTPV` extract a variable-width field from an accumulator using `DSPControl.pos`, set or clear EFI depending on whether the extraction is valid, and write the extracted field to a GPR.
- `EXTPDP`/`EXTPDPV` perform extraction and decrement/update `DSPControl.pos`.
- `RDDSP`/`WRDSP` move selected DSPControl fields to/from GPRs.
- `SHILO`/`SHILOV` shift an accumulator left or right depending on a 6-bit shift encoding.
- `MTHLIP` writes a GPR into the low accumulator half, moves old low to high, and toggles/adds/subtracts 32 from `DSPControl.pos`.

`SPECIAL3_LX` and `INSV`:

- `LWX`, `LHX`, and `LBUX` are indexed loads from `GPR[rt] + GPR[rs]`.
- `INSV` uses `DSPControl.pos` and `DSPControl.scount` to splice low bits from `rs` into `rt` while preserving the high and low unaffected portions of `rt`.

`SPECIAL3_ADDU_QB`:

- Packed byte arithmetic: `ADDU.QB`, `SUBU.QB`, `ADDU_S.QB`, and `SUBU_S.QB` operate per byte and update DSPControl on carry/borrow/saturation. `SUBU_S.QB` uses VEX `Iop_QSub8Ux4` for the saturated result and separately computes underflow flags.
- Unsigned/signed byte-halfword multiply cases: `MULEU_S.PH.QBL`, `MULEU_S.PH.QBR`, `MULEQ_S.W.PHL`, and `MULEQ_S.W.PHR`.
- Packed halfword arithmetic: `ADDU.PH`, `SUBU.PH`, `ADDQ.PH`, `SUBQ.PH`, `ADDU_S.PH`, `SUBU_S.PH`, `ADDQ_S.PH`, and `SUBQ_S.PH`, including signed/unsigned overflow and saturation handling.
- Carry/modular/reduction operations: `ADDSC`, `ADDWC`, `MODSUB`, and `RADDU.W.QB`.
- Signed word saturation: `ADDQ_S.W` and `SUBQ_S.W`.
- Q-format multiply cases: `MULQ_S.PH` and `MULQ_RS.PH`, including special handling for `0x8000 * 0x8000`.

`SPECIAL3_CMPU_EQ_QB`:

- `CMPU.EQ.QB`, `CMPU.LT.QB`, and `CMPU.LE.QB` compare byte lanes and write results to DSPControl ccond bits.
- `PICK.QB` and `PICK.PH` choose lanes from `rs` or `rt` based on DSPControl ccond bits.
- `CMPGU.*.QB` produce a compact GPR bitmask instead of writing DSPControl.
- `CMP.EQ.PH`, `CMP.LT.PH`, and `CMP.LE.PH` compare signed halfword lanes and write ccond bits.
- `PRECRQ.QB.PH`, `PRECR.QB.PH`, `PRECRQU_S.QB.PH`, `PRECRQ.PH.W`, `PRECRQ_RS.PH.W`, `PRECR_SRA.PH.W`, `PRECR_SRA_R.PH.W`, and `PACKRL.PH` pack, round, shift, and saturate lanes.
- `CMPGDU.*.QB` both write a compact GPR result and update DSPControl ccond bits.

`SPECIAL3_SHLL_QB`, partial:

- `SHLL.QB` and `SHLLV.QB` left-shift byte lanes, detect non-sign-preserving overflow per byte, set DSPControl bit `0x00400000`, and pack the low byte of each shifted lane.
- `SHRL.QB` and `SHRLV.QB` logical right-shift byte lanes.
- `SHRA.QB` and `SHRAV.QB` arithmetic right-shift byte lanes by immediate or register low bits, explicitly constructing sign-fill masks.
- `SHRA_R.QB` rounds before arithmetic right shift for immediate shifts.
- `SHRAV_R.QB` begins at line 6199 and continues outside this chunk; visible code masks the register shift count to three bits, computes `shift - 1` for the rounding addend, and handles the first two byte lanes before the line-range cutoff.

## Dependencies

This chunk depends on:

- VEX IR types and constructors from `libvex_ir.h`.
- Guest state layouts from `libvex_guest_mips32.h` and `libvex_guest_mips64.h`, especially `VexGuestMIPS32State.guest_DSPControl` and DSP accumulator fields.
- VEX frontend globals from `main_globals.h`, especially `mode64`, `irsb`, and trace flags used by `DIP`.
- MIPS helper declarations and inline IR helpers from `mips_defs.h`.
- Register/accumulator/DSPControl helper implementations in `guest_mips_toIR.c`.
- Instruction-field layout assumptions in `mips_defs.h`.
- Endianness compile-time macros `_MIPSEL`/`_MIPSEB` used by the shared `load()` helper.

The static functions in this chunk are not externally visible. Their practical entry path is the later dispatcher code in the same file, outside the requested range.

## Risks And Edge Cases

- The chunk is manually expanded per lane, with extensive repeated masks and shifts. Small constant mistakes can affect only one lane and are hard to detect visually.
- Several cases update `DSPControl` multiple times in sequence. Later updates read `getDSPControl()` again, so correctness depends on VEX statement ordering preserving prior writes in the generated IR.
- `putDSPControl()` writes the supplied expression verbatim. Any caller that fails to preserve reserved or unrelated bits will clobber them.
- `putAcc(ac0, ...)` has side effects beyond the accumulator by updating `HI`/`LO`; callers must account for this aliasing.
- The first two decoder functions return `0` for unmatched subfunctions because they lack a `default: return -1`; this may be intentional due to outer decode filtering, but the behavior is visible in this chunk.
- `WRDSP` contains a `mode64 ? ... : ...` expression inside code that already asserted `!mode64`, leaving dead MIPS64-specific masking logic in a MIPS32-only path.
- Some variable-shift code mixes decoded register numbers and register contents. For example, visible `SHRAV.QB` result selection compares `mkU32(rs) & 0x7` even though the shift amount was otherwise derived from `getIReg(rs) & 0x7`; this may be a latent bug or a consequence of a naming/semantic convention that must be checked against adjacent chunks and tests.
- The line range stops in the middle of `SHRAV_R.QB`. Any analysis of that case's final result packing, zero-shift handling, and break/default behavior requires the next chunk.
- Saturation flag masks vary by instruction (`0x00100000`, `0x00200000`, `0x00400000`, `0x00800000`). Cross-checking them requires the DSP ASE specification or existing tests, not just this chunk.

## Unresolved Cross-Chunk References

- The top-level exported entry point `disDSPInstr_MIPS_WRK()` is outside this chunk, so the exact opcode-to-helper dispatch and caller expectations for `0` versus `-1` are unresolved here.
- `disDSPInstr_MIPS_WRK_Special3()` is outside this chunk and maps `SPECIAL3` function fields to these static helper families.
- The rest of `disDSPInstr_MIPS_WRK_Special3_SHLL_QB()` begins at line 6240 and includes the completion of `SHRAV_R.QB`, all remaining halfword/word shift cases, its `default` handling, and its final return.
- Later helper families for `ADDUH.QB/MUL.PH`, `DPA.W.PH`, and `APPEND/PREPEND/BALIGN` are outside this chunk.
- The semantic contracts for `getIReg`, `putIReg`, `getAcc`, `getDSPControl`, `putLO`, `putHI`, and accumulator layout are declared in included headers and implemented in `guest_mips_toIR.c`, not in this file.
- Validation coverage for these instructions is not visible in this chunk; correctness has to be checked against tests or specification-driven cases elsewhere in the repository.


### chunk_f6e3c09707ed_0002 lines 6240-9680

# Chunk Research: chunk_f6e3c09707ed_0002

Source path: `sources/valgrind/VEX/priv/guest_mipsdsp_toIR.c`
Line range: 6240-9680

## Scope

This chunk is the closing part of Valgrind VEX's MIPS DSP ASE instruction translator. It starts inside the `SHRAV_R.QB` case of `disDSPInstr_MIPS_WRK_Special3_SHLL_QB`, then contains the remainder of that decoder family, the complete `ADDUH_QB`, `DPAW_PH`, and `APPEND` Special3 decoder helpers, the Special3 function-field dispatcher, and the exported `disDSPInstr_MIPS_WRK` opcode dispatcher.

The code translates decoded 32-bit MIPS instructions (`cins`) into VEX IR statements. It is not an interpreter: each case builds IR expressions with `newTemp`, `assign`, `unop`, `binop`, `IRExpr_ITE`, `putIReg`, `putAcc`, and `putDSPControl`, then returns `0` for handled encodings or `-1` for unsupported switch arms.

## APIs And Decoder Surface

- `disDSPInstr_MIPS_WRK_Special3_SHLL_QB(cins)` is partially visible. The chunk includes the tail of `SHRAV_R.QB` and complete cases for packed halfword and word shifts:
  - `SHLL.PH`, `SHRA.PH`, `SHLLV.PH`, `SHRAV.PH`
  - `SHLL_S.PH`, `SHRA_R.PH`, `SHLLV_S.PH`, `SHRAV_R.PH`
  - `SHLL_S.W`, `SHRA_R.W`, `SHLLV_S.W`, `SHRAV_R.W`
  - `SHRL.PH`, `SHRLV.PH`
- `disDSPInstr_MIPS_WRK_Special3_ADDUH_QB(cins)` decodes halving, rounded halving, and multiply DSP operations selected by `sa`: `ADDUH.QB`, `SUBUH.QB`, `ADDUH_R.QB`, `SUBUH_R.QB`, `ADDQH.PH`, `SUBQH.PH`, `ADDQH_R.PH`, `SUBQH_R.PH`, `MUL.PH`, `MUL_S.PH`, `ADDQH.W`, `SUBQH.W`, `ADDQH_R.W`, `SUBQH_R.W`, `MULQ_S.W`, and `MULQ_RS.W`.
- `disDSPInstr_MIPS_WRK_Special3_DPAW_PH(cins)` decodes accumulator-oriented dot-product and multiply-accumulate instructions selected by `sa`: `DPA.W.PH`, `DPS.W.PH`, `MULSA.W.PH`, unsigned byte dot products, Q-format saturating dot products, cross-lane variants, and saturating accumulate variants such as `DPAQ_SA.L.W`, `DPSQ_SA.L.W`, `MAQ_SA.W.PHL/PHR`, `DPAQX_SA.W.PH`, and `DPSQX_SA.W.PH`.
- `disDSPInstr_MIPS_WRK_Special3_APPEND(cins)` decodes bit packing operations selected by `sa`: `APPEND`, `PREPEND`, and `BALIGN`.
- `disDSPInstr_MIPS_WRK_Special3(cins)` dispatches Special3 `function` values to the specific helper families, including helpers defined before this chunk.
- `disDSPInstr_MIPS_WRK(cins)` is the exported entry point for this source file's DSP decoder. It dispatches opcode `0x00` to Special, `0x1C` to Special2, and `0x1F` to Special3.

## Control Flow

The local control-flow pattern is switch-driven decoding:

1. Extract instruction fields with helpers such as `get_rs`, `get_rt`, `get_rd`, `get_sa`, `get_acNo`, `get_function`, and `get_opcode`.
2. Select an instruction implementation by `sa`, `function`, or opcode.
3. Assert 32-bit guest mode with `vassert(!mode64)` for every visible instruction case.
4. Allocate typed IR temporaries, build lane-wise arithmetic or bit-manipulation expressions, and emit guest-state writes.
5. `break` from handled cases and return `0`; unsupported case defaults return `-1`.

Within cases, most control flow is encoded as IR conditionals rather than C branches. Examples include zero shift amounts preserving the source register, saturation choosing `0x7fff`, `0x8000`, `0x7fffffff`, or `0x80000000`, and accumulator saturation selecting 64-bit min/max values. C-level `if` branches are used where the immediate shift amount is known at translation time, especially for `rs == 0`, `rd == 0`, `rd == 1`, `rd == 31`, and the `BALIGN` special cases.

## State And Data Effects

- General-purpose integer registers are read with `getIReg(rs/rt)` and written with `putIReg(rd/rt, ...)`.
- Accumulators `ac0` through `ac3` are read with `getAcc(ac)` and written with `putAcc(ac, ...)`; writes to `ac0` also maintain HI/LO compatibility in the helper defined before this chunk.
- `DSPControl` is updated with sticky overflow/saturation flags. This chunk uses masks including `0x400000` for shift overflow, `0x00200000` for multiply overflow, and `1 << (ac + 16)` or equivalent for accumulator-specific overflow flags.
- Packed byte and halfword instructions decompose 32-bit registers with `Iop_32to16`, `Iop_32HIto16`, `Iop_16to8`, and `Iop_16HIto8`, then rebuild results with `Iop_8HLto16`, `Iop_16HLto32`, and bitwise OR.
- Signedness is instruction-specific: arithmetic shifts and Q-format multiply use signed extensions (`Iop_8Sto32`, `Iop_16Sto32`, `Iop_32Sto64`, `Iop_MullS32`), while unsigned byte dot products and logical shifts use unsigned extensions or `Iop_Shr32`.
- Saturating instructions both clamp destination values and set `DSPControl`; non-saturating halving operations generally just compute truncated or rounded half results.

## Dependencies

- Local helper definitions outside or before this range provide `putDSPControl`, `putAcc`, `getDSPControl`, `getAcc`, `getIReg`, `putIReg`, `putHI`, `putLO`, field extractors, and decode logging via `DIP`.
- The implementation depends on VEX IR constructors and opcodes from `libvex_ir.h`, including integer conversions, shifts, multiplies, comparisons, `IRExpr_ITE`, and packed halving ops such as `Iop_HAdd8Ux4`, `Iop_HSub8Ux4`, and `Iop_HSub16Sx2`.
- Guest-state layout comes from MIPS guest headers and helpers such as `VexGuestMIPS32State`, `accumulatorGuestRegOffset`, and `mode64`.
- Dispatch integration depends on opcode/function grouping in the surrounding MIPS front end: only opcode `0x1F` reaches the Special3 dispatcher that owns most of this chunk.

## Risks And Invariants

- The chunk starts mid-case. Lines 6240-6275 complete `SHRAV_R.QB`; the field extraction, temp declarations, and first two byte lanes are in the previous chunk.
- Shift counts must be masked correctly: variable byte/halfword operations use low 3 or 4 bits, while word operations use low 5 bits. Incorrect masks change architectural behavior for large shift operands.
- Several rounded shift cases compute `shift_amount - 1`; they rely on zero-shift guards or IR conditionals to avoid meaningful use of the underflowed amount.
- Saturation and flag-setting logic is duplicated across lanes and cases. Copy/paste mistakes are plausible; this chunk already contains repeated identical `putDSPControl` calls in `SHLL.PH` and `SHLL_S.PH` high-half handling.
- Many `DSPControl` writes read the current value after earlier writes in the same translated instruction. The order of emitted IR statements is therefore part of the intended sticky-flag behavior.
- Accumulator saturation in `DPAQ*_SA`/`DPSQ*_SA` cases compares high/low halves manually. Signed carry/borrow and sign-extension checks are delicate and should be validated against the MIPS DSP ASE specification or existing tests before modification.
- `APPEND`, `PREPEND`, and `BALIGN` sometimes do nothing for selected immediate values (`PREPEND rd == 0`, `BALIGN rd == 0 or 2`). That may be intentional architecture behavior, but it is a visible no-write path.
- The `DIP` strings are diagnostic-only but can mislead debugging if mismatched; examples in this range include minor formatting inconsistencies such as missing commas in some multiply/accumulate strings.

## Unresolved Cross-Chunk References

- The beginning of `disDSPInstr_MIPS_WRK_Special3_SHLL_QB`, including its local variable declarations and the first part of `SHRAV_R.QB`, is before line 6240.
- Earlier Special3 helpers dispatched by `disDSPInstr_MIPS_WRK_Special3` are outside this chunk: `ABSQ_SPH`, `EXTR_W`, `LX`, `INSV`, `ADDU_QB`, and `CMPU_EQ_QB`.
- Special and Special2 opcode dispatch targets, reached by the exported `disDSPInstr_MIPS_WRK`, are defined earlier in the same source file.
- Exact architectural intent for DSPControl bit positions, accumulator numbering, and instruction field extraction is defined by helpers and MIPS DSP ASE documentation outside this chunk.
- Tests or translator callers that exercise this decoder are not visible here, so behavioral coverage for saturation, rounding, and no-write immediate cases cannot be confirmed from this range alone.

