# Research: sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e06eabb2c1a0_0001: lines 1-16345
- chunk_5459e7e5d846_0002: lines 16346-32509
- chunk_54806463f855_0003: lines 32510-48900
- chunk_3b28e04a7717_0004: lines 48901-65037
- chunk_8df37834e2c8_0005: lines 65038-80668
- chunk_cf7dfda34488_0006: lines 80669-96916
- chunk_6b2e6b69b8db_0007: lines 96917-113094
- chunk_0b1fa77de3cf_0008: lines 113095-129318
- chunk_55393b117205_0009: lines 129319-145454
- chunk_18fe1dc0c4c9_0010: lines 145455-161686
- chunk_f2d931212540_0011: lines 161687-177366
- chunk_a4a65986fb03_0012: lines 177367-193646
- chunk_b2b86224e3c6_0013: lines 193647-210627
- chunk_75b55c167d23_0014: lines 210628-227203
- chunk_d8761ecf6911_0015: lines 227204-243676
- chunk_11926dec4db9_0016: lines 243677-260395
- chunk_6a104bde9465_0017: lines 260396-277055
- chunk_81b0bf6cecaa_0018: lines 277056-294011
- chunk_239b297768e9_0019: lines 294012-310240
- chunk_af5046abbd2e_0020: lines 310241-318945

## Synthesized Findings

### chunk_e06eabb2c1a0_0001 lines 1-16345

# Chunk Research: chunk_e06eabb2c1a0_0001

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 1-16345

## Scope

This chunk is the opening slice of the Arm intrinsics metadata JSON used by Rust's `stdarch` tooling. The file is a top-level JSON array of intrinsic records; each record describes one Arm ACLE/NEON/SVE intrinsic name, C-style arguments, return type, register preparation metadata, supported architectures, and instruction mnemonic alternatives.

Within lines 1-16345, 493 records start. The first 492 records are complete in this chunk; the last record starts at line 16340 and continues past the requested range. The visible records break down as:

- 8 `Neon` CRC32 records, `__crc32b` through `__crc32w`, for A32 and A64.
- 194 `SVE2` records covering absolute difference/accumulate, long/wide add, ADCL, pairwise add, and AES families.
- 291 `SVE` records covering absolute difference, absolute value, absolute compare, add, address generation, logical AND/reduction, arithmetic shift right, and the start of wide arithmetic shift right.

The chunk begins at the JSON array opener and the `__crc32b` record. It ends inside `svasr_wide[_n_s16]_z`: line 16345 is still in that record's argument list, so its return type, register preparation, architecture, instructions, and closing braces are outside this chunk.

## Data Shape And APIs

Every record starting in this range uses the same schema:

- `SIMD_ISA`: one of `Neon`, `SVE`, or `SVE2`.
- `name`: ACLE intrinsic name pattern. Bracketed suffixes, such as `svabd[_f32]_m`, are later normalized by consumers by removing `[` and `]`, producing Rust-facing keys like `svabd_f32_m`.
- `arguments`: C declaration fragments such as `svbool_t pg`, `svint16_t op1`, `uint32_t b`, or scalar immediate-style forms like `uint16_t op2`.
- `return_type.value`: C type string for the result. This chunk includes scalar integer/float returns, vector returns (`svint*`, `svuint*`, `svfloat*`), and predicate returns (`svbool_t`).
- `Arguments_Preparation`: per-argument metadata keyed by argument name. In this range the visible entries are register mappings only; no immediate min/max constraints appear in the starting records.
- `Architectures`: `["A32", "A64"]` for the 8 CRC32 Neon records and `["A64"]` for all visible SVE/SVE2 records.
- `instructions`: a list of acceptable instruction sequences. A sequence may be one mnemonic, such as `["SABA"]`, or a multi-instruction form such as `["MOVPRFX", "ASR"]`.

The main API surface represented here is declarative, not executable. The records describe intrinsic signatures and instruction expectations consumed by repository tools. The data names are still C/ACLE names, not final Rust function definitions.

## Intrinsic Families In This Chunk

The ordered families visible in the range are:

- Lines 2-225: `Neon` CRC32/CRC32C scalar checksum intrinsics `__crc32*`, mapping to `CRC32B`, `CRC32H`, `CRC32W`, `CRC32X`, and CRC32C variants.
- Lines 226-1625: `SVE2` absolute difference accumulate and long accumulate variants: `svaba`, `svabalb`, and `svabalt`.
- Lines 1626-4671: `SVE`/`SVE2` absolute difference families: predicated `svabd` forms, scalar `_n_` forms, integer/floating variants, and SVE2 long bottom/top forms `svabdlb`/`svabdlt`.
- Lines 4672-5329: `SVE` absolute value `svabs` for floating and signed integer vectors, with `_m`, `_x`, and `_z` predicate behaviors.
- Lines 5330-6073: `SVE` absolute comparison aliases `svacge`, `svacgt`, `svacle`, and `svaclt`, including vector and scalar `_n_` forms.
- Lines 6074-6965: `SVE2` adjacent accumulate and carry add families: `svadalp`, `svadclb`, and `svadclt`.
- Lines 6966-11830: `SVE`/`SVE2` add families: predicated `svadd`, scalar `_n_` variants, reduction/accumulating `svadda`, SVE2 narrow high/long/wide add families `svaddhnb`, `svaddhnt`, `svaddlb`, `svaddlbt`, `svaddlt`, and pairwise `svaddp`.
- Lines 11831-12127: `SVE` vector add reductions `svaddv`.
- Lines 12128-12775: `SVE2` wide add bottom/top families `svaddwb` and `svaddwt`.
- Lines 12776-13207: `SVE` address-generation helpers `svadrb`, `svadrh`, `svadrw`, and `svadrd` with base/index/offset naming.
- Lines 13208-13313: `SVE2` AES helpers `svaesd`, `svaese`, `svaesimc`, and `svaesmc`.
- Lines 13314-15372: `SVE` logical AND and AND-reduction forms `svand`, `svand_n`, and `svandv`, including predicate `svand[_b]_*`.
- Lines 15373-16268: `SVE` arithmetic shift right `svasr` for vector and scalar shift counts, with `_m`, `_x`, and `_z` predicate modes.
- Lines 16269-16345: start of `SVE` wide arithmetic shift right `svasr_wide[_n_s16]_*`; `_m` and `_x` are complete, `_z` is only partially visible.

Instruction mnemonics visible in this slice include `CRC32*`, `SABA`/`UABA`, `SABALB`/`UABALB`, `SABALT`/`UABALT`, `FABD`, `SABD`/`UABD`, `ABS`/`FABS`, `FACGE`, `FACGT`, `SADALP`/`UADALP`, `ADCLB`, `ADCLT`, `ADD`, `FADD`, `FADDA`, `ADDP`, `FADDP`, `SADDV`/`UADDV`, `FADDV`, `SADDWB`/`UADDWB`, `SADDWT`/`UADDWT`, `ADR`, `AESE`, `AESD`, `AESMC`, `AESIMC`, `AND`, `ANDV`, `ASR`, `ASRR`, and `MOVPRFX`.

## Control Flow

There is no runtime control flow inside this JSON chunk. The effective control flow is in consumers:

1. `intrinsic-test` opens `intrinsics_data/arm_intrinsics.json`, deserializes the full array, filters for `SIMD_ISA == "Neon"`, normalizes names by stripping brackets, converts C types to `ArmIntrinsicType`, converts `Arguments_Preparation` immediate metadata into constraints when present, and stores architecture tags.
2. `stdarch-verify` includes the full JSON with `include_bytes!`, deserializes all records, normalizes names by stripping brackets, parses return and argument C types into its local `Type` model, records const/immediate arguments from declaration text, and inserts records into a `HashMap` by normalized name.
3. Verification compares generated Rust function metadata against the JSON-derived signature map. Instruction checking is intentionally weak: the parser keeps only the first mnemonic of the first listed instruction sequence, and the deeper instruction comparison branch is disabled.

For this chunk specifically, only the 8 `Neon` CRC32 records participate in the runtime sampling path of `intrinsic-test`, because that parser filters out SVE and SVE2. The SVE/SVE2 records primarily feed `stdarch-verify` signature/name/type checks.

## State And Data Semantics

This chunk introduces no mutable program state. Its state is static metadata:

- Type state is encoded as C strings and must be recognized by the consumer type parsers. The visible SVE types include `svbool_t`, `svint8_t`/`svint16_t`/`svint32_t`/`svint64_t`, `svuint8_t`/`svuint16_t`/`svuint32_t`/`svuint64_t`, and `svfloat16_t`/`svfloat32_t`/`svfloat64_t`.
- Predicate behavior is encoded in names (`_m`, `_x`, `_z`) plus `svbool_t pg` arguments and predicate register mappings such as `Pg.B`, `Pg.H`, `Pg.S`, and `Pg.D`.
- Tied or destructive operand behavior is encoded in register strings like `Zop1.H|Ztied1.H`, `Zop1.S|Ztied1.S`, and `Zop1.D|Ztied1.D`.
- Scalar duplication or lane-wide scalar use is suggested by register strings with `[*]`, such as `Zop2.H[*]`, `Zop2.S[*]`, and `Zop2.D[*]`.
- Architecture availability is explicit. CRC32 entries are both A32 and A64; all SVE/SVE2 entries visible here are A64-only.

All visible `Arguments_Preparation` values in records starting in this chunk are register mappings. Downstream parsers support immediate ranges too, but this range does not exercise that metadata shape.

## Dependencies

Direct repository consumers and related dependencies visible from the codebase:

- `sources/rust/library/stdarch/crates/intrinsic-test/src/arm/json_parser.rs` defines the strict deserialization shape for the runtime intrinsic-test tool. It uses `serde`, `serde_json`, `ArgPrep`, `Constraint`, `Argument`, `ArgumentList`, and `ArmIntrinsicType`.
- `sources/rust/library/stdarch/crates/intrinsic-test/src/arm/mod.rs` calls `get_neon_intrinsics`, sorts/dedups records, filters unsupported return/argument categories, applies skip lists, and uses architecture tags to omit A64-only entries on A32 targets.
- `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs` defines a separate JSON parser for full-file signature verification, including SVE/SVE2 type parsing and name normalization.
- `sources/rust/library/stdarch/ci/intrinsic-test.sh` invokes `intrinsic-test` with `intrinsics_data/arm_intrinsics.json` for non-x86 targets.
- `sources/rust/library/stdarch/vendor.yml` lists `intrinsics_data/arm_intrinsics.json` as vendored data.
- External semantic dependency: the record contents mirror Arm ACLE/intrinsics documentation and instruction names. The repository code treats this JSON as authoritative reference metadata for signatures and listed instructions.

The JSON itself has no imports, but changing field names, type strings, or metadata shapes must remain compatible with both Rust parser implementations.

## Risks And Edge Cases

- The range ends mid-record. Any chunk-local JSON parser limited exactly to lines 1-16345 will see invalid JSON and an incomplete `svasr_wide[_n_s16]_z` record.
- Name normalization removes only square brackets. Families with embedded bracketed type placeholders and suffixes must still match generated Rust names after that simple transform; typo-level differences would surface as missing definitions in `stdarch-verify`.
- `serde(deny_unknown_fields)` is used in the intrinsic-test Arm parser's nested structs/enums. Adding unknown fields to return types or argument-preparation shapes can break that tool even if the verifier parser would ignore them.
- The verifier parser keeps only the first instruction of the first instruction sequence, so multi-sequence entries involving `MOVPRFX`, fallback instruction choices, or `ASR` versus `ASRR` are not fully checked.
- SVE/SVE2 records in this chunk are A64-only. If an architecture tag is accidentally changed to include A32, downstream filtering and generated API expectations can become wrong.
- Register strings carry important semantics but are mostly opaque to the visible Rust parsers. A malformed register name may deserialize successfully while still being semantically wrong relative to Arm ACLE documentation.
- Predicate mode suffixes `_m`, `_x`, and `_z` have distinct inactive-lane behavior in SVE. The JSON expresses these through names and register/tied operand patterns, but the chunk does not contain executable behavior to validate that distinction.
- Scalar `_n_` records rely on argument type and register metadata to distinguish duplicated scalar operands from vector operands. Mistakes here can pass basic type parsing while misrepresenting the intended instruction form.
- The first 8 CRC32 records are the only visible records in this chunk used by the runtime `intrinsic-test` Neon filter; most of the chunk depends on separate verification coverage rather than generated runtime tests.

## Unresolved Cross-Chunk References

- The `svasr_wide[_n_s16]_z` record starts at line 16340 but continues beyond line 16345. Its full return type, preparation metadata, architecture, instruction sequences, and closing delimiter must be read in the next chunk.
- Later `svasr_wide` element sizes and additional SVE/SVE2 families are outside this chunk.
- Earlier context is not needed for the JSON array opener, but full-file validity depends on the closing array and all subsequent records.
- Generated Rust definitions corresponding to these JSON records are outside this file, mainly under `core_arch` generated Arm/SVE modules.
- The data-generation or vendoring process that produced `arm_intrinsics.json` is not present in this chunk; only consumer references are visible elsewhere in the repository.
- Full instruction semantics, target-feature gating, and run-time behavior are external to this metadata and require cross-checking against generated Rust code and Arm ACLE documentation.


### chunk_5459e7e5d846_0002 lines 16346-32509

# Chunk Research: chunk_5459e7e5d846_0002

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 16346-32509

## Scope

This chunk is a JSON data slice from the ARM intrinsics reference file used by `stdarch`. It contains metadata records for AArch64 SVE and SVE2 intrinsics: public intrinsic names, C-style argument signatures, return types, register/immediate preparation metadata, architecture tags, and expected instruction mnemonics.

The requested range starts inside the record for `svasr_wide[_n_s16]_z`, whose object begins at line 16340, and ends inside the record for `svcmpne[_s32]`, whose object ends at line 32536. Counting records that overlap the range, the slice covers 487 intrinsic objects: 485 complete records plus one partial boundary record at each end. The visible `name` fields inside the requested line range run from `svasr_wide[_n_s32]_m` at line 16378 through `svcmpne[_s32]` at line 32508.

## APIs And Data Surface

There are no executable functions or Rust exports in this chunk. The API surface is data consumed by tooling and verification code.

Each intrinsic object follows the file-level schema:

- `SIMD_ISA`: either `SVE` or `SVE2` in this chunk.
- `name`: ACLE-style intrinsic spelling, often with bracketed optional type components such as `svcmpge[_n_s32]`.
- `arguments`: ordered C-like parameter declarations, usually `svbool_t pg` plus vector/scalar operands, or data/vector operands for non-predicated SVE2 operations.
- `return_type.value`: vector, predicate, scalar, or `void` return type. This chunk returns mostly `svbool_t` predicates and SVE vector types.
- `Arguments_Preparation`: per-argument register/immediate metadata, including lane widths such as `Pg.B`, `Pg.H`, `Pg.S`, `Pg.D`, tied registers such as `Zop1.S|Ztied1.S`, scalar/vector splat forms such as `Zop2.D[*]`, and lane immediates in lane-form operations.
- `Architectures`: always includes `A64` for records overlapping this chunk.
- `instructions`: one or more alternative instruction sequences. Many predicated merging/zeroing forms include `MOVPRFX` followed by the operation.

Major intrinsic families visible in the chunk:

- Shift families: `svasr_wide` and `svasrd`.
- SVE2 bit manipulation/bit select families: `svbcax`, `svbdep`, `svbext`, `svbgrp`, `svbsl`, `svbsl1n`, `svbsl2n`.
- Bitwise clear and predicate-break families: `svbic`, `svbrka`, `svbrkb`, `svbrkn`, `svbrkpa`, `svbrkpb`.
- Complex arithmetic families: `svcadd`, `svcdot`, `svcdot_lane`, `svcmla`, `svcmla_lane`.
- Clamp and count/last-active families: `svclamp`, `svclasta`, `svclastb`, `svcls`, `svclz`.
- Comparison families: `svcmpeq`, `svcmpeq_wide`, `svcmpge`, `svcmpge_wide`, `svcmpgt`, `svcmpgt_wide`, `svcmple`, `svcmple_wide`, `svcmplt`, `svcmplt_wide`, and the start of `svcmpne`.

## Control Flow

The chunk has no runtime control flow. Its control-flow effect is indirect:

- JSON deserialization must succeed before downstream tools can inspect individual intrinsics.
- `stdarch-verify` loads `arm_intrinsics.json`, removes `[` and `]` from ACLE names, parses argument and return types, and compares the resulting signature map against Rust ARM intrinsic declarations.
- The verifier treats `instructions` as advisory metadata. Current code only keeps the first mnemonic from the first listed instruction sequence, and a larger instruction-checking block is disabled because ACLE instruction listings are not always a stable compiler-output oracle.
- `crates/intrinsic-test` also deserializes this JSON with strict field handling before filtering for Neon records. These SVE/SVE2 records are not selected by that parser's Neon filter, but malformed fields in this chunk can still break whole-file parsing.

The repeated `_m`, `_x`, and `_z` variants encode ACLE predication behavior in data rather than code. `_m` forms typically use tied destination/source registers, `_x` forms allow destructive/tied operation where appropriate, and `_z` forms frequently list `MOVPRFX` plus the operation to model zeroing behavior.

## State

This chunk defines immutable reference data only:

- No mutable state, allocation, I/O, or side effects are present in the source slice.
- State-like invariants are encoded structurally: record order, normalized name spelling, argument order, register-preparation strings, and instruction alternatives.
- All overlapping records are A64-only SVE/SVE2 records. Parsed counts from overlapping objects are 364 `SVE` records and 123 `SVE2` records.
- Return types are dominated by predicate-returning comparisons (`svbool_t`) and vector-returning arithmetic/bit operations. Scalar returns appear in `svclasta`/`svclastb` style last-active extraction records.

## Dependencies

Visible and inferred dependencies:

- JSON consumers depend on stable field names: `SIMD_ISA`, `name`, `arguments`, `return_type`, `Arguments_Preparation`, `Architectures`, and `instructions`.
- Type parsing depends on known ARM/SVE C type spellings such as `svbool_t`, `svint8_t`, `svuint64_t`, `svfloat16_t`, `float16_t`, and scalar integer types.
- Register metadata depends on ARM notation conventions used throughout the file, including `Pg.*`, `Zop*.*`, `Ztied*.*`, `Zdata.*`, and `[*]` splat markers.
- Architecture metadata depends on downstream handling of `A64`.
- Instruction metadata depends on consumers understanding SVE/SVE2 mnemonics such as `ASR`, `ASRD`, `BCAX`, `BDEP`, `BEXT`, `BGRP`, `BIC`, `BRKA`, `BSL`, `CADD`, `CDOT`, `CMLA`, `CLASTA`, `CLASTB`, `CLS`, `CLZ`, `FCADD`, `FCMLA`, `FCLAMP`, `FCMEQ`, `FCMGE`, `FCMGT`, `FCMLE`, `FCMLT`, `FCMNE`, `CMP*`, `SCLAMP`, and `UCLAMP`.
- Repository consumers visible nearby include `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs`, `sources/rust/library/stdarch/crates/intrinsic-test/src/arm/json_parser.rs`, and the CI wrapper `sources/rust/library/stdarch/ci/intrinsic-test.sh`.

## Risks And Edge Cases

- Boundary risk: line 16346 is not an object boundary. The partial leading record includes only the tail of `svasr_wide[_n_s16]_z`; prior lines are needed for its name, arguments, return type, and most preparation metadata.
- Boundary risk: line 32509 cuts through `svcmpne[_s32]`; later lines are needed for its arguments, return type, register preparation, architecture, and instruction list.
- Schema drift risk: `intrinsic-test` uses strict deserialization for its ARM JSON parser. Adding unexpected keys, changing capitalization, or altering value shapes can break parsing before any per-ISA filtering.
- Name normalization risk: bracketed names are later normalized by removing `[` and `]`. Any change to bracket placement can alter generated lookup keys, for example turning `svcmpge[_n_s32]` into a different Rust-facing name.
- Instruction metadata risk: many entries list multiple legal instruction sequences or `MOVPRFX` prefixes. Consumers that assume one instruction per intrinsic may under-approximate the accepted forms.
- Register-preparation risk: tied-register annotations and element-width suffixes are semantically significant. Changing `Zop1.S|Ztied1.S`, `Pg.H`, or `Zop2.D[*]` can change verification constraints even if the C signature is unchanged.
- Comparison alias risk: less-than/less-equal families often encode compare-against-reversed or unsigned aliases through `CMPGE`/`CMPHS`, `CMPGT`/`CMPHI`, `CMPLE`/`CMPLS`, `CMPLT`/`CMPLO`, and floating-point `FCM*` variants. Manual edits can accidentally swap signed, unsigned, and floating semantics.
- ISA tagging risk: this chunk mixes `SVE` and `SVE2`. Incorrectly tagging SVE2-only families such as `svbcax`, `svbdep`, `svbext`, `svbgrp`, or integer complex arithmetic as plain SVE would overstate availability.

## Unresolved Cross-Chunk References

- The complete `svasr_wide[_n_s16]_z` object begins before this chunk and must be reviewed in the previous chunk for its full signature and metadata.
- The complete `svcmpne[_s32]` object continues after this chunk, and later `svcmpne` variants are outside the range.
- Earlier and later chunks are needed to verify whole-file JSON ordering, duplicate-name handling, and whether all type/ISA families are complete.
- The actual Rust intrinsic declarations compared against these records live outside this JSON file and are surfaced to `stdarch-verify` through generated `arm_functions!` data.
- The source of truth for ACLE semantics and instruction alternatives is external to this chunk; this data file records those semantics but does not explain how they were generated or validated.


### chunk_54806463f855_0003 lines 32510-48900

# Chunk Research: chunk_54806463f855_0003

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 32510-48900

## Scope

This chunk is a middle slice of the generated ARM intrinsics metadata JSON used by Rust stdarch verification and intrinsic-test tooling. The requested range starts inside the `svcmpne[_s32]` JSON object and ends inside the `sveortb[_n_s64]` object, so boundary context from lines 32506-32509 and 48901-48911 is needed to identify those two records.

The overlapping data covers 513 intrinsic records: 511 complete records plus the two boundary records. All visible records target architecture `A64`; 459 are tagged `SVE` and 54 are tagged `SVE2`. There is no executable Rust or C code in this range, only structured metadata entries with `SIMD_ISA`, `name`, `arguments`, `return_type`, `Arguments_Preparation`, `Architectures`, and `instructions` fields.

## APIs And Data Defined

The chunk describes a large contiguous run of AArch64 SVE/SVE2 intrinsic APIs:

- Comparison and predicate-producing operations: `svcmpne`, `svcmpne_wide`, `svcmpuo`, and `svcntp_b*`.
- Predicate-controlled unary/count/compact operations: `svcnot`, `svcnt`, `svcnt{b,d,h,w}`, `svcnt{b,d,h,w}_pat`, and `svcompact`.
- Tuple/vector construction and duplication operations: `svcreate2`, `svcreate3`, `svcreate4`, `svdup`, `svdup_lane`, `svdupq`, and `svdupq_lane`.
- Conversion operations: `svcvt_f16`, `svcvt_f32`, `svcvt_f64`, `svcvt_s16`, `svcvt_s32`, `svcvt_s64`, `svcvt_u16`, `svcvt_u32`, `svcvt_u64`, `svcvtlt_*`, `svcvtnt_*`, `svcvtx_f32`, and `svcvtxnt_f32`.
- Arithmetic and dot-product operations: `svdiv`, `svdivr`, `svdot`, and `svdot_lane`.
- Logical/eor operations: `sveor3`, `sveor`, `sveorbt`, and the beginning of `sveortb`.

The records map C-style Arm intrinsic names and signatures to expected Rust-facing API contracts. Names keep Arm's bracketed type markers, for example `svdiv[_f32]_m`; consumers strip or normalize these markers when comparing against Rust intrinsic names. Arguments use Arm type strings such as `svbool_t`, `svint32_t`, `svfloat64_t`, scalar `int*_t`/`uint*_t`/`float*_t`, `bool`, and `enum`. Return types include scalable vector types, predicate `svbool_t`, scalar count `uint64_t`, and tuple returns from `svcreate{2,3,4}`.

`Arguments_Preparation` records register or operand-placement metadata. Common patterns include predicate registers `Pg.B/H/S/D`, vector operands `Zop*` with lane suffixes `.B/.H/.S/.D`, tied destination forms such as `Zop1.S|Ztied1.S` or `Zinactive.D|Ztied.D`, scalar lane broadcasts such as `Zop2.S[*]`, general/scalar register slots such as `Xop` and `Wop`, and tuple inputs such as `Zdata.D`. Instruction metadata lists accepted lowering sequences such as `CMPNE`, `FCMUO`, `CNOT`, `CNT`, `CNTP`, `COMPACT`, `TBL`, `SCVTF`, `UCVTF`, `FCVT*`, `FDIV`, `FDIVR`, `SDIV`, `UDIV`, `SDOT`, `UDOT`, `FDOT`, `DUP`, `CPY`, `FDUP`, `FCPY`, `DUPM`, `EOR3`, `EOR`, `EORBT`, and `EORTB`, often with alternative `MOVPRFX`-prefixed sequences.

## Control Flow

There is no runtime control flow in this JSON chunk. The effective processing flow is in downstream tooling:

1. Load the full `arm_intrinsics.json` array as `Vec<JsonIntrinsic>`.
2. Parse each record's name, argument strings, return type, architecture tags, and optional preparation/instruction metadata.
3. Normalize C-style Arm intrinsic signatures into the type model used by stdarch tests.
4. Compare or generate tests for Rust-exposed ARM intrinsics.

Within the metadata itself, control semantics are expressed by intrinsic suffixes and operand conventions. `_m`, `_x`, and `_z` variants encode the predication/merge behavior expected of consumers. `MOVPRFX` alternatives indicate operations that may require a prefix move to implement zeroing, merging, or destination preparation. Tied-register annotations describe destructive or accumulator-style dataflow without creating actual control branches in this file.

## State And Data Effects

The chunk has no mutable local state and performs no reads or writes by itself. It is reference data for tool state built at parse time.

The important state modeled by the data is architectural vector state: scalable vector registers, predicate registers, tied destinations, inactive lanes, tuple vector groups, scalar operands, and immediate/pattern-like operands. For example, conversion/division/logical records distinguish preserving inactive lanes (`_m`), don't-care inactive lanes (`_x`), and zeroing behavior (`_z`) through argument lists, register-preparation metadata, and expected instruction sequences.

Because this file is consumed as strict structured data, malformed fields affect verification state rather than runtime application state. A wrong argument string, return type, architecture tag, or intrinsic name can make stdarch's exposed Rust functions look missing, mismatched, or incorrectly typed. A wrong instruction sequence can weaken or misdirect instruction-lowering expectations even if the signature still parses.

## Dependencies

- `sources/rust/library/stdarch/crates/intrinsic-test/src/arm/json_parser.rs` parses this JSON schema with `serde` into `JsonIntrinsic`, `ReturnType`, and `ArgPrep`. It expects the exact field names used here, including `SIMD_ISA`, `Arguments_Preparation`, `Architectures`, and `instructions`.
- The intrinsic-test parser currently filters for `SIMD_ISA == "Neon"` in `get_neon_intrinsics`, but its schema definitions still constrain the shape of this shared ARM metadata file.
- `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs` includes `../../../intrinsics_data/arm_intrinsics.json`, parses all ARM records, and compares documented signatures against Rust functions emitted by `stdarch_verify::arm_functions!`.
- The records depend on stdarch's ARM type parser recognizing SVE types such as `svbool_t`, `svcount_t`, `svfloat32x4_t`, `svint64_t`, and scalar aliases such as `float16_t`.
- The `instructions` field depends on accepted Arm assembler mnemonics and lowering aliases. Many entries list multiple legal sequences, especially `MOVPRFX` plus the core operation.

## Risks And Invariants

- JSON schema fidelity is an invariant. The parser uses `deny_unknown_fields` for key structures, so unexpected or misspelled fields can fail parsing instead of being ignored.
- Signature strings are API contracts. Changing `name`, `arguments`, or `return_type.value` can create verification failures or incorrect test generation even when the underlying Rust implementation is unchanged.
- The bracketed suffix notation in `name` must remain consistent because consumers normalize it mechanically. For example, `svdup[_n]_u32`, `svcvt_f32[_s64]_z`, and `sveor[_u16]_m` carry overload, scalar, type, and predication information in their spelling.
- Register-preparation metadata must stay aligned with the argument list. Tied-register forms, lane suffixes, and broadcast markers such as `[*]` are easy to break in copy-generated families and are important for destructive, widening, scalar-broadcast, and predicated forms.
- Instruction alternatives are semantically significant. Dropping `MOVPRFX` alternatives can make valid predicated implementations look invalid; adding overly broad alternatives can hide lowering regressions.
- SVE and SVE2 tagging matters. The tail includes SVE2-only families such as `sveor3`, `sveorbt`, `sveortb`, and some dot-product forms; mis-tagging them as plain SVE would overstate target-feature availability.
- Repeated families must preserve element-width coverage and signed/unsigned symmetry. This chunk has many generated grids over `s8/s16/s32/s64`, `u8/u16/u32/u64`, and `f16/f32/f64`; omissions can affect only one overload and be hard to notice manually.

## Unresolved Cross-Chunk References

- The previous chunk contains the start and complete metadata for `svcmpne[_s16]` at lines 32476-32505. This chunk begins at line 32510, inside the next record's argument list for `svcmpne[_s32]`, whose object starts at line 32506.
- The next chunk contains the lines after 48900 that finish `sveortb[_n_s64]` and continue with `sveortb[_n_s8]` and the remaining `sveortb` variants. The requested range stops after the `Architectures` value for `sveortb[_n_s64]`, before its `instructions` field.
- The surrounding JSON array opening, earlier Neon/SVE/SVE2 records, later records, and final array closing are outside this chunk; this slice cannot be parsed as standalone JSON.
- The actual Rust implementations of the listed intrinsics are outside this data file, under stdarch's ARM/AArch64 modules and generated verification metadata. This chunk alone cannot prove whether every listed intrinsic is implemented.
- The authoritative Arm documentation semantics for each mnemonic are not embedded here. This chunk records expected signatures and instruction mnemonics, but detailed lane behavior, exception behavior, and target-feature gating are resolved by external Arm specs and downstream stdarch code.


### chunk_3b28e04a7717_0004 lines 48901-65037

# Chunk Research: chunk_3b28e04a7717_0004

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 48901-65037

## Scope And Shape

This chunk is a contiguous slice of the large ARM intrinsic metadata JSON array. It starts at the tail of a previous `sveortb` object, with only that object's `Architectures` and `instructions` fields visible at lines 48901-48910, then continues through 508 visible `name` entries. It ends inside the `svld1uh_gather_[s64]index_s64` object at lines 65018-65037, before that object's architecture and instruction fields. The first fully visible object is `sveortb[_n_s8]` at lines 48912-48942, and the last fully closed object visible in this chunk is `svld1uh_gather_[s32]offset_u32` at lines 64987-65017.

The data is declarative rather than executable: each object describes one Rust/ACLE-style ARM SVE or SVE2 intrinsic variant by intrinsic name, argument list, return type, register allocation hints, architecture availability, and one or more candidate instruction sequences. All visible entries target `A64`.

Within this range, the visible ISA split is 163 `SVE2` entries and 345 `SVE` entries. The range is dominated by SVE/SVE2 families from `sveortb` through early `svld1uh_gather` records:

- SVE2 bitwise/reduction and arithmetic families: `sveortb`, `svhadd`, `svhsub`, `svhsubr`, `svhistcnt`, and `svhistseg`.
- SVE scalar/vector element manipulation and extraction families: `sveorv`, `svexpa`, `svext`, `svextb`, `svexth`, `svextw`, `svget2`, `svget3`, `svget4`, `svindex`, `svinsr`, `svlasta`, and `svlastb`.
- SVE load families: contiguous `svld1`, gather `svld1_gather`, vector-numbered `svld1_vnum`, read-only/replicating `svld1ro` and `svld1rq`, sign-extending `svld1sb`, `svld1sh`, `svld1sw`, zero-extending `svld1ub`, and early `svld1uh` gather variants.

## APIs And Data Contract

Each complete intrinsic record follows a stable schema:

- `SIMD_ISA`: either `SVE` or `SVE2`.
- `name`: intrinsic spelling, often with bracketed template markers such as `svhadd[_n_s16]_m`, `svld1_gather_[s32]offset[_u32]`, or concrete overload-like names such as `svindex_s16`.
- `arguments`: ordered C/ACLE type strings, including vector types (`svint32_t`, `svuint64_t`, `svfloat16_t`), predicate masks (`svbool_t pg`), scalar immediates (`uint64_t imm_index`), and pointers (`const uint16_t *base`).
- `return_type`: usually a `value` entry with either an SVE vector type or scalar lane type.
- `Arguments_Preparation`: per-argument register binding metadata for most instruction-backed records. Tuple extractors such as `svget2`, `svget3`, and `svget4` visibly omit instruction and argument-preparation metadata in this slice, implying generation logic must have a special path for tuple accessors.
- `Architectures`: always includes `A64` in visible entries.
- `instructions`: instruction alternatives, often a single opcode row and sometimes multiple rows to model tied operands or required `MOVPRFX` sequences.

Representative examples:

- `sveortb[_n_s8]` maps an even vector, vector operand, and scalar-lane replicated operand to `EORTB` or `MOVPRFX; EORTB`, with register forms `Zeven.B|Ztied.B`, `Zop1.B`, and `Zop2.B[*]`.
- `svexpa[_f16]` maps an unsigned integer vector operand to a floating vector return via `FEXPA`, using `Zop.H`.
- `svhadd[_n_s16]_m`, `_x`, and `_z` share the same public argument/return types but differ in tied register and `MOVPRFX` preparation, which encodes the semantic distinction between merge, don't-care, and zeroing predicate forms.
- `svlasta[_u16]` and `svlastb[_f16]` reduce a vector under a predicate into a scalar result using `LASTA` or `LASTB`.
- `svld1uh_gather_[s32]offset_u32` describes a predicated gather load from `const uint16_t *base` with signed 32-bit vector offsets, returning `svuint32_t` and lowering to `LD1H`.

## Control Flow And Generation Semantics

There is no in-file imperative control flow. The effective control flow is imposed by downstream consumers that iterate the JSON array and interpret each object.

The chunk's ordering is meaningful for family grouping. It starts in the `sveortb` SVE2 family, progresses through simple SVE operations, then large SVE2 half-add/subtract families, then SVE indexing/extraction/load families. A generator can process records linearly, but must treat bracketed `name` fragments as part of the intrinsic naming contract, not as JSON syntax.

Instruction alternatives encode lowering decisions:

- Many SVE2 arithmetic records list both direct operation and `MOVPRFX`-prefixed forms. The `svhadd[_n_s16]_m` record has `SHADD` and `MOVPRFX, SHADD` alternatives, while `_x` variants can include two direct `SHADD` alternatives plus one prefixed alternative because either operand may be tied.
- `_z` variants commonly require `MOVPRFX` before the arithmetic instruction, reflecting zeroing preparation before the predicated operation.
- Non-mutating SVE records such as `FEXPA`, `INDEX`, `INSR`, `LASTA`, `LASTB`, and many load records usually contain one direct instruction row or repeated direct rows.
- Gather load families encode addressing mode through argument names and register classes: `base` may be vector base registers (`Zbases.S`/`Zbases.D`) or scalar pointer registers (`Xbase`), and index/offset vectors use `Zindices.*` or `Zoffsets.*`.

## State And Register Metadata

Persistent state is not mutated by this JSON file. The key state-like content is the register/operand contract in `Arguments_Preparation`.

Important register metadata patterns visible in this chunk:

- Predicate masks use element-width-specific predicate registers such as `Pg.B`, `Pg.H`, `Pg.S`, and `Pg.D`.
- Vector operands use width-specific `Z` registers such as `Zop.B`, `Zop.H`, `Zop.S`, and `Zop.D`.
- Tied operands are encoded with pipe alternatives such as `Zop1.H|Ztied1.H`, `Zop2.H[*]|Ztied2.H[*]`, and `Zeven.B|Ztied.B`.
- Scalar duplicated/vector-immediate forms use `[*]` suffixes, for example `Zop2.H[*]` for `_n_` SVE2 arithmetic forms.
- Scalar base pointer loads use `Xbase`; vector base gathers use `Zbases.S` or `Zbases.D`.
- Tuple getter records (`svget2`, `svget3`, `svget4`) expose tuple argument and immediate index types but no visible instruction list. Downstream consumers need to supply or recognize a non-instruction lowering path for these.

The most frequent instruction families in this chunk are `MOVPRFX`-assisted SVE2 operations, half-add/subtract opcodes (`SHADD`, `UHADD`, `SHSUB`, `UHSUB`, `SHSUBR`, `UHSUBR`), SVE loads (`LD1B`, `LD1H`, `LD1W`, `LD1D`, `LD1SB`, `LD1SH`, `LD1SW`, read-only and replicate forms), and lane/element operations (`EXT`, `LASTA`, `LASTB`, `INSR`, `INDEX`).

## Dependencies And Consumers

Visible dependencies are schema-level and toolchain-level rather than Rust module imports:

- The JSON depends on the surrounding `arm_intrinsics.json` array for syntactic validity. This chunk alone is not valid standalone JSON because it begins and ends inside objects.
- It depends on consumers understanding Arm SVE/SVE2 ACLE type names and instruction mnemonics.
- It depends on code generation or validation logic elsewhere in `stdarch` to interpret `SIMD_ISA`, `Arguments_Preparation`, `Architectures`, and `instructions` consistently.
- It depends on downstream register-class parsing for compact metadata strings such as `Zop2.S[*]|Ztied2.S[*]`.
- It depends on target feature gating for `SVE` versus `SVE2`; all records visible here are `A64`, but SVE2 records require stricter feature gating than SVE records.

## Risks

- Boundary risk: lines 48901-48910 are the tail of a previous object and lines 65018-65037 are the start of an object that continues beyond the chunk. Any merge step must combine adjacent chunks before validating object completeness.
- Schema optionality risk: some visible records, notably `svget2`, `svget3`, and `svget4`, lack `Arguments_Preparation` and `instructions`. Consumers that assume instruction-backed metadata for every record may fail or generate incomplete bindings.
- Near-duplicate drift risk: the chunk has hundreds of family variants whose only differences are lane width, signedness, predicate suffix (`_m`, `_x`, `_z`), scalar versus vector operand, and register class. A single inconsistent register suffix, return type, or instruction row can affect only one overload and be hard to notice.
- Tied-register risk: `MOVPRFX` alternatives and `Ztied*` operands encode important destructive/in-place constraints. Mishandling these strings can produce incorrect instruction selection for predicated SVE2 arithmetic.
- Feature-gating risk: `SVE2` records are interleaved with `SVE` records. A generator that keys only on architecture `A64` would expose SVE2 intrinsics under insufficient target features.
- Memory-addressing risk: gather load names distinguish vector base, scalar base with index, and scalar base with offset forms. The metadata uses different argument names and register classes (`bases`, `base`, `indices`, `offsets`); consumers must not normalize these away.
- Type-extension risk: sign-extending and zero-extending load families (`svld1sb`, `svld1sh`, `svld1sw`, `svld1ub`, `svld1uh`) return wider signed or unsigned vectors while loading narrower memory element types. This is easy to mis-model if pointer element type is used as the return width.

## Unresolved Cross-Chunk References

- The `sveortb` object whose instruction list ends at lines 48901-48910 begins before this chunk. Its `name`, arguments, and return type must be read from the previous chunk to validate the complete record.
- The `svld1uh_gather_[s64]index_s64` object begins at lines 65018-65037 but continues into the next chunk. Its `Architectures`, `instructions`, and closing delimiter are unresolved here.
- The broader `svld1uh` family continues after this chunk, so signed/unsigned index and offset coverage cannot be assessed from this range alone.
- Earlier `sveortb` variants and later load variants outside the range are needed to verify whether every signedness/width/addressing combination is present.
- This report does not determine downstream Rust API names, cfg attributes, or generated test coverage; those consumers are outside the requested source range.


### chunk_8df37834e2c8_0005 lines 65038-80668

# Chunk Research: chunk_8df37834e2c8_0005

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 65038-80668

## Scope

This chunk covers a large middle section of the ARM intrinsic metadata JSON used by Rust `stdarch`. The visible data is entirely declarative: a sequence of SVE and SVE2 intrinsic records for predicated loads, gathers, structure loads, first-faulting loads, non-faulting loads, and non-temporal loads. There is no executable code in this range, but the records define API signatures and instruction/register mappings consumed by verification and intrinsic-test tooling.

The range starts inside the tail of a preceding `LD1H` record at lines 65038-65048, then contains complete records from `svld1uh_gather_[s64]index_u64` onward. It ends inside the `svldnt1sw_gather_[u64]index_u64` record at line 80668, just before that object is closed on the following lines.

## APIs and Data Records

- The chunk contributes named intrinsic metadata records. Each record has a common schema: `SIMD_ISA`, `name`, `arguments`, `return_type.value`, `Arguments_Preparation`, `Architectures`, and `instructions`.
- All visible records target `Architectures: ["A64"]`.
- The visible ISA split is mostly SVE, with an SVE2 tail for non-temporal gather and extending-load forms. The chunk contains 423 visible `SIMD_ISA: "SVE"` entries and 81 visible `SIMD_ISA: "SVE2"` entries; this count includes the partial final record whose opening fields are inside the range.
- The chunk exposes API names for these families:
  - `svld1uh_*` and `svld1uw_*`: unsigned halfword/word loads that widen into 32-bit or 64-bit integer vector results.
  - `svld2*`, `svld3*`, and `svld4*`: structure loads returning tuple vector types such as `svint32x2_t`, `svuint8x3_t`, and `svfloat64x4_t`.
  - `svldff1*`: first-faulting scalar, gather, sign-extending, zero-extending, and `vnum` load variants.
  - `svldnf1*`: non-faulting scalar and `vnum` load variants, including extending byte/halfword/word forms.
  - `svldnt1*`: non-temporal scalar, gather, and `vnum` load variants.
  - `svldnt1sb*`, `svldnt1sh*`, and `svldnt1sw*`: SVE2 non-temporal sign-extending gather loads. The final `svldnt1sw_gather_[u64]index_u64` record is only partially inside this chunk.
- Return types are ARM SVE C intrinsic types, for example `svfloat16_t`, `svint64_t`, `svuint32_t`, and tuple types like `svfloat32x3_t`. The JSON is a source of truth for matching Rust intrinsic wrappers/tests against the ARM reference signatures.

## Control Flow

- This file has no local branches or functions. Runtime or test behavior is data driven by downstream parsers.
- Consumers parse the top-level JSON array into intrinsic records, then match by `name` against Rust-side declarations or generated tests.
- The implied control flow for each record is:
  1. Load the intrinsic by `name`.
  2. Validate or generate a function signature from `arguments` and `return_type.value`.
  3. Map source arguments and derived address expressions through `Arguments_Preparation`.
  4. Associate the intrinsic with one or more expected instruction mnemonics from `instructions`.
- Some records list the same instruction mnemonic twice in nested instruction arrays, especially contiguous and `vnum` structure load forms. This likely preserves generator/test expectations about accepted instruction spellings or variants, so duplicate-looking instruction lists should not be collapsed without checking the parser contract.

## State and Addressing Semantics

- The chunk is immutable metadata. It does not mutate repository or runtime state by itself.
- Predicate arguments are consistently represented as `svbool_t pg` and prepared into predicate registers whose lane suffix matches the element width: `Pg.B`, `Pg.H`, `Pg.S`, or `Pg.D`.
- Contiguous loads generally prepare `base` as `Xbase`; `vnum` forms add derived index expressions such as `vnum * svcntb()`, `vnum * svcnth()`, `vnum * svcntw()`, or `vnum * svcntd()` mapped to `Xindex`.
- Gather forms use several addressing shapes:
  - Scalar base plus vector indices or offsets, mapping `indices` to `Zindices.S`/`Zindices.D` or `offsets` to `Zoffsets.S`/`Zoffsets.D`.
  - Vector base forms such as `gather[_u32base]` and `gather[_u64base]`, mapping base vectors to `Zbases.S` or `Zbases.D`, sometimes with scalar `Xoffset`.
  - Scaled-index expressions such as `indices * 2`, `indices * 4`, or `indices * 8` mapped to `Zoffsets.D` for sign/zero-extending gather loads where the instruction takes byte offsets.
- `instructions` in this range are all load mnemonics. Visible mnemonics include `LD1H`, `LD1W`, `LD2B/H/W/D`, `LD3B/H/W/D`, `LD4B/H/W/D`, `LDFF1B/H/W/D`, `LDFF1SB/SH/SW`, `LDNF1B/H/W/D`, `LDNF1SB/SH/SW`, and `LDNT1B/H/W/D`, `LDNT1SB/SH/SW`.

## Dependencies

- `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs` includes this JSON with `include_bytes!("../../../intrinsics_data/arm_intrinsics.json")`, deserializes it with `serde_json`, and verifies Rust-side signatures against parsed intrinsic metadata.
- `sources/rust/library/stdarch/ci/intrinsic-test.sh` passes `intrinsics_data/arm_intrinsics.json` to the `intrinsic-test` binary for non-x86 targets.
- `sources/rust/library/stdarch/vendor.yml` lists `intrinsics_data/arm_intrinsics.json`, so the file is tracked as vendored/reference data.
- Schema dependencies visible in the chunk include stable field names (`SIMD_ISA`, `Arguments_Preparation`, `Architectures`, `instructions`) and exact ARM ACLE type spellings. Tooling that consumes this file likely assumes these strings remain exact.
- Architectural dependencies are ARM A64 SVE/SVE2 instruction availability and ACLE naming conventions for SVE load intrinsics.

## Risks and Maintenance Notes

- The chunk boundaries split JSON objects. A per-file merge must account for the previous chunk's record ending at lines 65038-65048 and the next chunk's closing lines for `svldnt1sw_gather_[u64]index_u64`.
- The `name` strings encode overload/addressing semantics with bracket syntax such as `[_u64base]`, `[s64]index`, and `[_f64]`. Small spelling changes can break lookups in verification tooling even when the record remains valid JSON.
- `Arguments_Preparation` keys are not always raw argument names; they can be expressions such as `indices * 4` or `vnum * svcntd()`. Consumers must treat these as structured generator metadata or exact strings, not as a simple argument-name map.
- Lane suffixes on registers (`.B`, `.H`, `.S`, `.D`) must agree with return type, predicate granularity, and instruction mnemonic. A typo can still produce valid JSON but invalid generated tests or wrong expected assembly.
- SVE and SVE2 records are interleaved by load family rather than separated into files. Feature gating or test selection must derive availability from `SIMD_ISA`, not from file position.
- Duplicate-looking instruction entries may be intentional. Deduplication, sorting, or schema-normalization scripts could change downstream expectations.
- This range is dominated by memory-access intrinsics, which are singled out in `stdarch-verify/tests/arm.rs` for generated runtime-test coverage. Changes here can affect both signature verification and generated load/store tests.

## Unresolved Cross-Chunk References

- The full intrinsic record immediately before `svld1uh_gather_[s64]index_u64` starts in the prior chunk and is only represented here by its closing `Arguments_Preparation`, `Architectures`, and `instructions` fields.
- The `svldnt1sw_gather_[u64]index_u64` record is not closed within this range; the next chunk contains its final closing brackets and subsequent `svldnt1sw` variants.
- The complete top-level JSON array opening, earlier NEON/SVE records, and later load/store families are outside this chunk.
- Exact parser behavior for fields such as `Arguments_Preparation` and duplicate instruction alternatives is defined outside this file in `stdarch-verify` and `intrinsic-test` code.
- The merged file report should reconcile this chunk with adjacent chunks to describe whole-file ordering, full schema invariants, and all ARM intrinsic families represented in `arm_intrinsics.json`.


### chunk_cf7dfda34488_0006 lines 80669-96916

# Chunk Research: chunk_cf7dfda34488_0006

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`  
Line range: 80669-96916

## Scope and Boundaries

This chunk is a contiguous slice of the ARM intrinsic metadata JSON. It starts in the closing lines of a preceding `svldnt1sw_gather_[u64]index_u64` object and ends before the closing lines of a following `svmin[_u32]_z` object. Within the requested range, there are 453 complete top-level intrinsic records from lines 80671-96889, plus two partial boundary records:

- Prior chunk owns the start of `svldnt1sw_gather_[u64]index_u64`, whose final lines are visible at 80669-80670.
- Next chunk owns the end of `svmin[_u32]_z`, which begins at 96890 and continues past 96916.

All complete records in this chunk target `Architectures: ["A64"]`. The complete records are split between `SIMD_ISA: "SVE2"` for the non-temporal gather-load block and `SIMD_ISA: "SVE"` for the arithmetic, compare, length, and reduction blocks.

## APIs and Data Shape

The chunk is declarative metadata, not executable Rust. Each complete object follows the file's standard intrinsic schema:

- `SIMD_ISA`: feature family selector, here `SVE2` or `SVE`.
- `name`: Arm C intrinsic spelling with bracketed optional name fragments such as `svmax[_u32]_m` or `svldnt1uh_gather_[s64]offset_s64`.
- `arguments`: ordered C-like argument declarations.
- `return_type.value`: C-like return type.
- `Arguments_Preparation`: map from argument names or computed expressions to expected assembly operand registers.
- `Architectures`: always `["A64"]` here.
- `instructions`: one or more acceptable instruction sequences.

The main complete API families are:

- Lines 80671-82242: SVE2 non-temporal gather loads: `svldnt1sw`, `svldnt1ub`, `svldnt1uh`, and `svldnt1uw`, using `LDNT1SW`, `LDNT1B`, `LDNT1H`, and `LDNT1W`.
- Lines 82243-82451: `svlen` vector-length count intrinsics, using `CNTB`, `CNTH`, `CNTW`, and `CNTD`.
- Lines 82452-82733: `svlogb` floating-point exponent extraction, using `FLOGB`.
- Lines 82734-87293: `svlsl`, `svlsl_wide`, `svlsr`, and `svlsr_wide`, using logical shift instructions `LSL`, `LSLR`, `LSR`, and `LSRR`.
- Lines 87294-90109: `svmad`, using `MAD` for integer forms and `FMAD` for floating-point forms.
- Lines 90110-90233: `svmatch`, returning predicates from `MATCH`.
- Lines 90234-94703: max-family intrinsics: `svmax`, `svmaxnm`, `svmaxnmp`, `svmaxnmv`, `svmaxp`, and `svmaxv`, using signed, unsigned, and floating max instructions.
- Lines 94704-96889: beginning of min-family intrinsics, from `svmin[_f16]_m` through `svmin[_u32]_x`, using `FMIN`, `SMIN`, and `UMIN`. The corresponding `svmin[_u32]_z` record is only partially visible at the end of the requested range.

## Control Flow Semantics

Consumers traverse this section as a JSON array of independent intrinsic descriptors. There is no local branching code, but the metadata encodes control-flow-like alternatives through name suffixes, predicate modes, and instruction alternatives.

Predicate suffixes are central:

- `_m` records preserve inactive lanes through tied inactive/source operands. Their `Arguments_Preparation` often contains tied alternatives such as `Zop1.H|Ztied1.H`.
- `_x` records model don't-care inactive lanes. They frequently list both direct instruction forms and `MOVPRFX`-prefixed forms.
- `_z` records model zeroing inactive lanes and generally require `MOVPRFX` before the arithmetic instruction.

Instruction alternatives are expressed as arrays under `instructions`. For example, many arithmetic records allow both a single instruction sequence and a `MOVPRFX` plus operation sequence. The verification layer must treat these alternatives as acceptable generated assembly patterns, not as multiple instructions that must all appear.

The gather-load records encode address calculation paths through argument names and preparation keys. Some records use base-vector forms such as `svuint32_t bases` or `svuint64_t bases`; others use scalar pointer base plus vector indices or offsets. Index forms may encode scaling in preparation keys, for example expressions like `indices * 4` in the adjacent visible boundary object, while offset forms pass the offset vector directly.

## State and Dependencies

The state represented here is type and operand-binding metadata:

- Predicate granularity is encoded by registers such as `Pg.B`, `Pg.H`, `Pg.S`, and `Pg.D`.
- Vector element width is encoded by register lanes such as `.B`, `.H`, `.S`, and `.D`.
- Tied operands use pipe-separated alternatives like `Zop1.S|Ztied1.S`, which indicate destructive or tied-register assembly forms.
- Scalar immediate or scalar element operands are represented with lane forms such as `Zop2.H[*]`, `Zop2.S[*]`, and `Zop2.D[*]`.
- Gather-load address operands use `Xbase`, `Xoffset`, `Zbases.S`, `Zbases.D`, `Zoffsets.S`, and `Zoffsets.D`.

Known local consumers include:

- `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs`, which includes the full `arm_intrinsics.json` and uses it for signature verification against generated Rust intrinsic metadata.
- `sources/rust/library/stdarch/crates/intrinsic-test/src/arm/json_parser.rs`, whose parser defines the accepted JSON field shape with `serde(deny_unknown_fields)`. That path filters for Neon when constructing runtime tests, but schema validity still matters for any consumer parsing the full file.

## Risks

The largest risk in this chunk is schema or spelling drift in a generated data file. Field names are case-sensitive, and `Arguments_Preparation` keys must line up with argument names or known computed expressions. A typo in a key such as `offsets`, `indices * 4`, or a tied register spelling may not look syntactically wrong in JSON but can break downstream verification or test generation.

The bracketed intrinsic-name fragments are also sensitive. Consumers commonly normalize names by removing `[` and `]`; inconsistent placement can cause Rust intrinsic names to mismatch Arm documentation entries or generated symbol names.

The instruction alternatives need careful interpretation. `MOVPRFX`-prefixed entries are alternative legal encodings for many predicated SVE operations. Treating the `instructions` list as an ordered mandatory list rather than alternatives would over-constrain verification.

Boundary risk is present because this requested line range does not align with full JSON object boundaries. Any merged report or automated extractor should avoid double-counting the partial `svldnt1sw_gather_[u64]index_u64` object at the start and the partial `svmin[_u32]_z` object at the end.

## Unresolved Cross-Chunk References

- The previous chunk contains the beginning and most of `svldnt1sw_gather_[u64]index_u64`; only its final instruction/closing lines are visible here.
- The next chunk contains the rest of `svmin[_u32]_z` and likely continues the remaining `svmin` widths and suffix modes after `svmin[_u32]_x`.
- The full min-family symmetry cannot be verified from this chunk alone because `svmin[_u64]`, remaining unsigned forms, and any trailing reductions are outside this line range.
- Register and instruction conventions should be reconciled with neighboring chunks containing the preceding load family entries and following min-family entries to detect omissions or asymmetric variants.


### chunk_6b2e6b69b8db_0007 lines 96917-113094

# Chunk Research: chunk_6b2e6b69b8db_0007

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 96917-113094

## Scope

This chunk is a data-only slice of the ARM intrinsic metadata JSON used by Rust `stdarch`. It contains SVE and SVE2 intrinsic records, not Rust executable code. Each complete record describes an intrinsic name template, C-style argument list, return type, argument-to-register/immediate preparation metadata, architecture tags, and one or more acceptable instruction sequences.

The requested range intersects 417 top-level JSON objects, 416 of which are fully contained. The first intersecting object, `svmin[_u32]_z`, begins before the chunk at line 96890; this chunk starts inside its `instructions` array at line 96917. The last complete object in the requested range is `svmul[_n_u8]_x` ending at line 113094. The next object, `svmul[_n_u8]_z`, starts at line 113095 and is outside this chunk.

All intersecting records target `"Architectures": ["A64"]`. The ISA split visible in this chunk is 289 SVE records and 128 SVE2 records.

## APIs And Data Surface

The source file's public surface is the intrinsic metadata schema consumed by repository tooling:

- `SIMD_ISA`: `"SVE"` or `"SVE2"` in this chunk.
- `name`: Arm intrinsic spelling template, with type suffixes in brackets such as `svmla[_f32]_m`; repository parsers remove `[` and `]` for the concrete Rust-facing name comparison.
- `arguments`: C-style argument declarations such as `svbool_t pg`, `svfloat32_t op1`, scalar `_n` operands such as `float32_t op3`, and lane immediates such as `uint64_t imm_index`.
- `return_type.value`: vector, scalar, or predicate return type.
- `Arguments_Preparation`: per-argument metadata mapping names like `op1`, `op2`, `op3`, `op`, and `pg` to abstract registers, tied operands, scalar splat forms, or empty immediate metadata.
- `Architectures`: all visible records are AArch64-only.
- `instructions`: one or more valid mnemonic sequences. Many predicated forms allow either a direct instruction or `MOVPRFX` followed by the operation.

Visible intrinsic families are:

- Min/reduction families: partial `svmin[_u32]_z`, `svmin` unsigned u64/u8 variants, `svminnm`, `svminnmp`, `svminnmv`, `svminp`, and `svminv`.
- Fused multiply-add/subtract families: `svmla`, `svmla_lane`, `svmlalb`, `svmlalb_lane`, `svmlalt`, `svmlalt_lane`, `svmls`, `svmls_lane`, `svmlslb`, `svmlslb_lane`, `svmlslt`, and `svmlslt_lane`.
- Matrix and widening/move families: `svmmla`, `svmov[_b]_z`, `svmovlb`, and `svmovlt`.
- Multiply-subtract and multiply families: `svmsb` and `svmul` through `svmul[_n_u8]_x`.

The main suffix dimensions are:

- Predication policy suffixes `_m`, `_x`, and `_z` for many SVE vector forms.
- Scalar operand marker `_n_...`, where an operand is a scalar C type but the preparation uses a vector lane/splat-like register notation such as `Zop2.S[*]` or `Zop3.H[*]`.
- Lane forms with `imm_index`, present on `svmla_lane`, `svmlalb_lane`, `svmlalt_lane`, `svmls_lane`, `svmlslb_lane`, and `svmlslt_lane`.
- Bottom/top half widening forms with `b` and `t` suffixes, such as `svmlalb`, `svmlalt`, `svmlslb`, `svmlslt`, `svmovlb`, and `svmovlt`.

## Control Flow

There is no runtime control flow in this JSON fragment. The effective control flow is in consumers that parse and validate it:

1. The JSON is parsed as a vector of intrinsic records.
2. Tooling filters or matches records by intrinsic name, ISA, target architecture, and argument/return signatures.
3. `Arguments_Preparation` is interpreted into constraints only when it encodes immediate bounds; register-only and empty records do not become test constraints.
4. `instructions` supplies acceptable assembly mnemonic alternatives for generated tests or verification expectations, including `MOVPRFX`-prefixed alternatives.

Within the data, `_m`, `_x`, and `_z` suffixes encode the predication behavior expected by the Arm intrinsic contract. The data expresses these differences through tied operands and instruction alternatives:

- `_m` forms commonly tie inactive lanes to `op1` using `Ztied1.*`.
- `_x` forms often allow both first and second operands to be tied, for example `Zop2.S|Ztied2.S`.
- `_z` forms generally use untied `Zop1.*` plus `MOVPRFX` alternatives, indicating zeroing behavior is implemented by prefixing or by a non-destructive destination setup.

Multiply-add/subtract families also expose alternative code-generation paths. For example, `svmla` entries can list `FMLA`/`MLA`, destructive `FMAD`/`MAD` alternatives, and `MOVPRFX` plus the operation. `svmls` and `svmsb` mirror that shape with `FMLS`/`MLS`, `FMSB`/`MSB`, and prefixed alternatives.

## State Represented

The chunk represents declarative state used by the standard-library architecture support tooling:

- Intrinsic identity state: name templates for SVE/SVE2 APIs.
- Type state: vector and scalar C types, including `svbool_t`, `svfloat{16,32,64}_t`, signed and unsigned integer vector types, scalar float/int types, and scalar return reductions.
- Operand preparation state: predicate register classes `Pg.B/H/S/D`, vector operand register classes `Zop*`, tied destination/source forms `Ztied*`, scalar-lane forms marked with `[*]`, and empty metadata for some immediates.
- Instruction-selection state: mnemonic alternatives for each intrinsic, including normal and `MOVPRFX`-prefixed sequences.
- Architecture gating state: all records in this chunk are A64, with the ISA field deciding whether the intrinsic is SVE or SVE2.

The source itself stores no mutable runtime state. Any mutable behavior appears only after consumers convert this metadata into tests, signature verification, generated calls, or instruction assertions.

## Dependencies

Direct repository dependencies visible for this chunk include:

- `sources/rust/library/stdarch/crates/intrinsic-test/src/arm/json_parser.rs`, which deserializes this schema. It defines `JsonIntrinsic`, accepts `Arguments_Preparation` as a map, parses register/immediate/empty argument preparation variants, removes brackets from `name`, converts C types to `ArmIntrinsicType`, and marks arguments whose names start with `imm` as constant.
- `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs`, which includes `../../../intrinsics_data/arm_intrinsics.json`, parses the full file, and verifies Rust intrinsic signatures against the Arm metadata. The same test notes that many SVE runtime tests are handled by the intrinsic-test tool rather than direct per-function runtime tests.
- `sources/rust/library/stdarch/ci/intrinsic-test.sh`, which runs `cargo run --bin intrinsic-test -- intrinsics_data/arm_intrinsics.json` for non-x86 targets.
- `sources/rust/library/stdarch/vendor.yml`, which lists `intrinsics_data/arm_intrinsics.json` as a vendored data artifact.

The data also depends semantically on Arm's SVE and SVE2 intrinsic specifications and instruction mnemonics. Instruction names visible here include `UMIN`, `FMINNM`, `FMINNMP`, `FMINNMV`, `FMINP`, `SMINP`, `UMINP`, `FMINV`, `SMINV`, `UMINV`, `FMLA`, `FMAD`, `MLA`, `MAD`, `FMLALB`, `SMLALB`, `UMLALB`, `FMLALT`, `SMLALT`, `UMLALT`, `FMLS`, `FMSB`, `MLS`, `MSB`, `FMLSLB`, `SMLSLB`, `UMLSLB`, `FMLSLT`, `SMLSLT`, `UMLSLT`, `FMMLA`, `SMMLA`, `UMMLA`, `AND`, `SSHLLB`, `USHLLB`, `SSHLLT`, `USHLLT`, `FMUL`, and `MUL`.

## Risks And Invariants

- Chunk boundary risk: the requested start line is inside `svmin[_u32]_z`, so a per-file summary must merge the pre-chunk `SIMD_ISA`, `name`, arguments, return type, and operand preparation for that object with this chunk's instruction tail.
- Chunk boundary risk: `svmul[_n_u8]_z` begins immediately after the chunk and completes the visible `_m`, `_x`, `_z` trio for `svmul[_n_u8]`; it is not part of this report's covered records.
- Schema fidelity is critical. `json_parser.rs` uses `serde(deny_unknown_fields)` on several nested types, so unexpected fields in return or argument preparation entries can fail parsing.
- Name-template normalization is bracket-sensitive. Consumers remove `[` and `]`; a malformed template such as an omitted bracket can silently change the normalized intrinsic name or prevent matching.
- Register preparation encodes semantics that are easy to lose in refactors: `Zop*` versus `Ztied*`, element suffix `.B/.H/.S/.D`, predicate suffixes, and scalar `[*]` forms all matter for generated checks.
- `Arguments_Preparation` entries for `imm_index` lane operands in this chunk are empty objects. The intrinsic-test parser treats names starting with `imm` as const arguments, but no min/max range is provided by these entries, so lane-index range validation must come from other type/signature rules or external knowledge.
- Instruction alternatives are ordered data, not just a set. Some records intentionally repeat the same mnemonic alternative multiple times to represent distinct operand encodings; deduplicating `instructions` could erase encoding coverage.
- SVE and SVE2 are mixed. Several lane/widening families are SVE2 while adjacent arithmetic families are SVE. Misclassifying `SIMD_ISA` would affect feature gating and test expectations.
- `_m`, `_x`, and `_z` variants often share signatures but differ in tied operands and instruction alternatives. Treating them as interchangeable would risk incorrect inactive-lane behavior.
- Floating `minnm`/multiply-add forms and integer min/multiply forms share family shapes but differ in NaN behavior, signedness, widening, and mnemonic choices; type suffixes must remain coupled to the instruction family.

## Unresolved Cross-Chunk References

- Lines before 96917 are required to fully describe `svmin[_u32]_z`, whose object starts at line 96890 and whose instruction array continues into this chunk.
- Lines after 113094 are required to describe `svmul[_n_u8]_z`, the missing zeroing variant after the contained `svmul[_n_u8]_m` and `svmul[_n_u8]_x` records.
- Earlier chunks likely contain the start of the `svmin` family for other unsigned widths and signed/floating min variants; this chunk only contains the tail of `svmin` plus following min families.
- Later chunks likely contain non-scalar `svmul` integer vector forms or subsequent intrinsic families after `svmul[_n_u8]_z`.
- The JSON metadata does not reveal the Rust module locations of each intrinsic implementation. Those live in `stdarch` Rust source and generated macro code outside this chunk.
- The metadata does not encode every immediate bound for lane forms visible here, despite carrying `imm_index` arguments. Valid lane ranges require consumer logic, Arm specification tables, or adjacent generated metadata outside this chunk.


### chunk_0b1fa77de3cf_0008 lines 113095-129318

# Chunk Research: chunk_0b1fa77de3cf_0008

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 113095-129318

## Scope

This chunk is a contiguous slice of the generated ARM intrinsics metadata JSON used by Rust `stdarch`. The range starts at the beginning of the `svmul[_n_u8]_z` object and ends inside the `svqadd[_u16]_m` object, immediately after its `return_type` value. Within the requested line range there are 475 intrinsic names visible: 474 complete JSON objects and one partial trailing object.

All visible records are SVE-family entries for AArch64. A structured pass over the visible names shows 342 `SVE` records and 133 `SVE2` records. The chunk covers multiplication, logical/predicate operations, negated floating-point fused operations, prefetch operations, predicate generation/tests, saturating absolute value, and the beginning of saturating add.

## APIs And Data Contract

The file is a top-level JSON array of intrinsic descriptors. Each descriptor in this chunk follows the same schema:

- `SIMD_ISA`: ISA family, here `SVE` or `SVE2`.
- `name`: Arm intrinsic spelling with bracketed optional type fragments such as `svmul[_s16]_m`; consumers strip `[` and `]` when comparing or generating names.
- `arguments`: C-style argument declarations, including vector types, predicates, scalar immediates, pointers, and `enum svprfop`.
- `return_type.value`: C-style return type, including vector types, `svbool_t`, scalar reduction returns, `bool`, and `void`.
- `Arguments_Preparation`: register binding metadata and immediate constraints keyed by argument name or by derived address expressions such as `index * 8`.
- `Architectures`: all visible records list `A64`.
- `instructions`: one or more accepted instruction sequences. These are mostly single opcodes or `MOVPRFX` plus an opcode for predicated destructive forms.

The local parser in `crates/intrinsic-test/src/arm/json_parser.rs` deserializes this shape with `serde`, denies unknown fields for parsed structs, converts `Arguments_Preparation` immediate min/max entries into test constraints, and marks arguments whose names start with `imm` as constants. The verification test in `crates/stdarch-verify/tests/arm.rs` includes this whole JSON file and checks Rust signatures against the parsed Arm reference metadata.

## Visible Intrinsic Families

The chunk contains these consecutive families:

- `svmul` at lines 113095-114291: tail of scalar-by-vector unsigned multiply (`svmul[_n_u8]_z`), then signed/unsigned integer vector multiply `_m`, `_x`, and `_z` forms, followed by lane multiply for floating, signed, and unsigned vector types.
- `svmulh` at lines 114293-116035: signed and unsigned high-half multiply for scalar `_n_*` and vector forms across 8/16/32/64-bit lanes, with `_m`, `_x`, and `_z` predicate variants.
- `svmullb` and `svmullt` at lines 116037-116939: SVE2 widening multiply of bottom or top halves, including scalar `_n_*`, vector, and lane-index forms. Lane forms carry `imm_index` constraints of `0..7` for 16-bit source lanes and `0..3` for 32-bit source lanes.
- `svmulx` at lines 116941-117593: floating-point multiply-extended forms for vector and scalar operands, across f16/f32/f64 and `_m`, `_x`, `_z` predicate policies.
- Logical and bit-select forms at lines 117595-118184 and 122040-124662: boolean `svnand`, `svnor`, and `svorn`; `svnbsl` for inverted bit select across signed and unsigned lane types; `svnot` for boolean and integer lane types; `svorr` for boolean, scalar, and vector OR forms.
- `svneg` at lines 118186-118842: floating and signed integer negation across f16/f32/f64 and signed integer widths, with `_m`, `_x`, and `_z` predicate policies.
- `svnmad`, `svnmla`, `svnmls`, and `svnmsb` at lines 118844-122038: negated floating fused multiply-add/subtract families, for vector and scalar `_n_*` operands over f16/f32/f64, again with `_m`, `_x`, `_z` variants.
- `svnmatch` at lines 119612-119734: SVE2 non-match comparisons for signed and unsigned 8/16-bit elements, returning `svbool_t`.
- `svorv` at lines 124664-124878: OR-across-vector reductions under a predicate, returning scalar signed or unsigned values by element width.
- Predicate operations at lines 124880-125624 and 126906-127214: `svpfalse`, `svpfirst`, `svpnext_b*`, `svpsel_lane_b*`, `svptest_any`, `svptest_first`, `svptest_last`, `svptrue_b*`, and `svptrue_pat_b*`.
- Polynomial multiply at lines 124924-125516: `svpmul`, `svpmullb`, `svpmullt`, and `_pair` variants, mostly SVE2 polynomial widening multiply data.
- Prefetch operations at lines 125626-126904: `svprfb`, `svprfd`, `svprfh`, and `svprfw` base, gather, offset/index, and `vnum` forms. These return `void` and encode `enum svprfop op` in the argument list.
- Saturating integer operations at lines 127216-129318: `svqabs` signed saturating absolute value, plus the start of signed and unsigned `svqadd` saturating add scalar and vector families. The trailing `svqadd[_u16]_m` record is incomplete in this chunk.

## Control Flow

There is no executable control flow in this JSON chunk. Runtime and test behavior is induced by consumers that parse this data:

1. CI invokes `crates/intrinsic-test` against `intrinsics_data/arm_intrinsics.json` for non-x86 targets.
2. The ARM JSON parser reads the full array and constructs `Intrinsic<ArmIntrinsicType>` records from parsed names, C signatures, architecture tags, and immediate constraints.
3. The parser strips bracket notation from names, maps return and argument types through `ArmIntrinsicType::from_c`, and converts immediate `minimum`/`maximum` metadata into inclusive `Constraint::Range(min..max + 1)`.
4. The generated intrinsic tests use those constraints to choose legal immediate values and validate signature compatibility.
5. `stdarch-verify` includes the same JSON and compares Rust-exposed ARM intrinsic signatures against the reference metadata. For most SVE intrinsics, runtime testing is delegated to the intrinsic-test tool rather than requiring per-function Rust tests.

The `instructions` arrays represent accepted lowering or assembly patterns rather than branches in this file. Multiple entries on one intrinsic usually mean several valid instruction sequences, especially destructive/tied forms and predicated forms that may require `MOVPRFX`.

## State And Semantics

The chunk is immutable reference data. The key state is the mapping from intrinsic name to type signature, predicate policy, register preparation, immediate range, architecture, and instruction sequence.

Predicate suffixes encode inactive-lane behavior and register tying:

- `_m` forms normally include an inactive or tied first vector operand such as `Zop1.*|Ztied1.*` or `Zinactive.*|Ztied.*`.
- `_x` forms use tied source/destination registers and leave inactive lanes architecturally unspecified or constrained by the instruction semantics.
- `_z` forms use untied source registers and commonly require `MOVPRFX` to zero inactive lanes before the operation.

Lane widths are tracked through register suffixes: `.B`, `.H`, `.S`, and `.D` correspond to 8, 16, 32, and 64-bit lanes. Predicate registers mirror element width with `Pg.B`, `Pg.H`, `Pg.S`, or `Pg.D`.

Scalar `_n_*` operands are represented as replicated vector registers using `[*]` in `Arguments_Preparation`, for example `Zop2.H[*]`. Some `_x` scalar saturating-add records permit tied scalar replication metadata such as `Zop2.H[*]|Ztied2.H[*]`.

Prefetch records are stateful only in the architectural sense: they return `void` and request memory prefetches. Their metadata maps base pointers to `Xbase`, gather bases/indices to vector registers, and derived indices such as `vnum * svcntb()` or `index * 8` to scalar address registers.

## Dependencies

Visible dependencies include Arm SVE/SVE2 C intrinsic type names such as `svbool_t`, `svint*_t`, `svuint*_t`, `svfloat*_t`, and `enum svprfop`. The Rust-side parser must also understand pointer declarations like `const void *base` and scalar integer arguments such as `uint64_t imm_index`.

The chunk depends on repository consumers outside the JSON file:

- `sources/rust/library/stdarch/crates/intrinsic-test/src/arm/json_parser.rs` for JSON deserialization, name normalization, argument parsing, and immediate constraint conversion.
- `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs` for signature verification against Rust ARM intrinsic declarations.
- `sources/rust/library/stdarch/ci/intrinsic-test.sh` for CI execution of the intrinsic-test binary with this JSON input.
- `sources/rust/library/stdarch/vendor.yml`, which lists `intrinsics_data/arm_intrinsics.json` as vendored data.

The semantic dependencies are Arm's official intrinsic catalog and instruction set definitions. Correctness requires each record's signature, ISA family, architecture tag, lane width, predicate behavior, immediate bounds, and instruction sequence to match the upstream Arm specification.

## Risks And Edge Cases

- The chunk ends inside `svqadd[_u16]_m`; a chunk-local JSON parser cannot parse the requested range as a complete array or even as a complete final object.
- The `instructions` field contains alternate sequences, not a single canonical lowering. Consumers that assume one sequence per intrinsic would lose valid `MOVPRFX` or destructive-form alternatives.
- Immediate ranges are closed in the JSON but converted to Rust range syntax with `max + 1`; off-by-one mistakes would generate invalid lane indices for `svmull*_lane`, `svpsel_lane_b*`, and pattern/immediate forms.
- Some `Arguments_Preparation` keys are expressions rather than literal argument names, such as `index * 8` and `vnum * svcntd()`. Parsers or validators that require exact argument-name keys would drop address-scaling metadata for prefetch forms.
- `_m`, `_x`, and `_z` suffixes share similar signatures but differ in tied registers and inactive-lane semantics. Collapsing them by base operation would be incorrect.
- SVE and SVE2 records are interleaved. A generator must preserve `SIMD_ISA` per record rather than assuming a family-wide ISA from neighboring records.
- The prefetch family uses `void` return type and `enum svprfop op`; these are unlike most vector-returning arithmetic records and may stress signature parsers or test generators.
- The chunk includes boolean predicate operations returning `svbool_t` or `bool`, scalar reductions returning primitive integers, and vector operations returning SVE vector types. Return-type handling must not assume one kind of result.

## Unresolved Cross-Chunk References

- The previous chunk is needed to see the records immediately before `svmul[_n_u8]_z`, including the rest of the scalar multiply family that begins before line 113095.
- The next chunk is needed to complete `svqadd[_u16]_m`, whose `Arguments_Preparation`, `Architectures`, and `instructions` fields continue after line 129318.
- The top and bottom of `arm_intrinsics.json` are outside this range, so this chunk alone cannot validate top-level JSON syntax, total record count, or whether commas around the boundary objects are correct.
- Type parsing, Rust declaration comparison, and test generation behavior are defined in other source files and are only inferred here from visible parser/test references, not from this JSON chunk itself.
- Upstream Arm source material that generated these records is not visible in this repository slice; exact spec conformance for each intrinsic remains a cross-source validation task.


### chunk_55393b117205_0009 lines 129319-145454

# Chunk Research: chunk_55393b117205_0009

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 129319-145454

## Scope

This chunk covers a large generated-data section of `arm_intrinsics.json` containing Arm SVE and SVE2 intrinsic metadata. The requested range starts inside the already-open record for `svqadd[_u16]_m` and ends inside the record for `svqsub[_u8]_z`; counting complete JSON objects that overlap the range gives 487 intrinsic records, from top-level object index 3847 through 4333.

The visible records are all AArch64-only metadata entries (`"Architectures": ["A64"]`) for saturating and saturating-rounding `svq*` families. The chunk is data, not Rust executable code: each object describes a C/Rust-facing intrinsic name, argument types, return type, argument-to-assembler operand preparation, required SIMD ISA (`SVE` or `SVE2`), and one or more expected instruction sequences.

The covered API families are:

- Saturating add/subtract and complex add: `svqadd`, `svqcadd`, `svqsub`.
- Saturating conversion and narrowing: `svqcvtn_*`, `svqrshrn*`, `svqrshrun*`, `svqshrn*`, `svqshrun*`.
- Saturating vector-length increment/decrement: `svqdecb/d/h/w`, `svqincb/d/h/w`, their `_pat` forms, and predicate-count forms `svqdecp`/`svqincp`.
- Saturating doubling multiply, multiply-long, and multiply-accumulate/subtract families: `svqdmlal*`, `svqdmlsl*`, `svqdmulh`, `svqdmull*`, `svqrdmlah`, `svqrdmlsh`, `svqrdmulh`, plus lane and scalar-duplicated `_n` forms.
- Saturating shifts: `svqrshl`, `svqshl`, signed-to-unsigned `svqshlu`, and narrowing shift-right families.
- Saturating negation: `svqneg`.
- Saturating rounded complex multiply-accumulate: `svqrdcmlah` and lane variants.

## APIs

Each JSON object has the same broad schema:

- `SIMD_ISA`: either `SVE` or `SVE2`. In this range, 151 overlapping records are `SVE` and 336 are `SVE2`.
- `name`: generated intrinsic spelling with bracketed type and suffix fragments such as `svqsub[_n_s32]_m`.
- `arguments`: ordered C-like argument list, commonly vector operands, predicates, scalar duplicated operands, immediates, lane indexes, or patterns.
- `return_type`: object with a `value` field, usually a scalar integer, an SVE vector, or a narrowed vector.
- `Arguments_Preparation`: lowering metadata that maps logical arguments to assembler operands or constraints.
- `Architectures`: always `["A64"]` in this chunk.
- `instructions`: one or more legal instruction sequences, often including a direct instruction and a `MOVPRFX`-prefixed alternative.

Important family-level API shapes:

- Predicated vector forms use suffixes `_m`, `_x`, and `_z` and take `svbool_t pg` plus one or more vector operands. Their predicate preparation uses `Pg.B`, `Pg.H`, `Pg.S`, or `Pg.D` matching element width.
- Unpredicated SVE forms such as `svqadd[_u32]`, `svqdmulh[_s16]`, or `svqsub[_s8]` omit `pg` and map operands directly to `Zop*` registers.
- Scalar-duplicated forms use `_n_` names and scalar argument types such as `int16_t`, `uint64_t`, or `uint8_t`; their preparation maps the scalar to a duplicated vector operand like `Zop2.H[*]`.
- Predicate-count forms use names like `svqdecp[_n_s32]_b16` and take `svbool_t pg`; the `_b8`/`_b16`/`_b32`/`_b64` suffix controls predicate granularity.
- Pattern forms add `enum svpattern pattern`, but this field has no explicit `Arguments_Preparation` metadata in the visible JSON records; the instruction mnemonic remains the same as the non-pattern form.
- Lane forms add `uint64_t imm_index` and constrain it in `Arguments_Preparation` with element-width-dependent minima and maxima.
- Complex forms add `uint64_t imm_rotation`; the visible metadata lists the argument but generally does not show explicit range preparation for `imm_rotation`.

## Control Flow

There is no runtime control flow in the chunk. The effective generation/control flow encoded by the data is declarative:

1. A downstream generator reads each top-level JSON object.
2. `SIMD_ISA` and `Architectures` decide feature and architecture gating for the generated intrinsic.
3. `arguments` and `return_type` define the public function signature.
4. `Arguments_Preparation` determines operand allocation, tied operands, predicate lane width, immediate validation, scalar duplication, or multi-vector packing.
5. `instructions` lists the accepted instruction sequence or alternatives used for code generation tests and lowering expectations.

The `_m`, `_x`, and `_z` records are separate objects rather than branches. Alternative assembly sequences are represented as multiple arrays under `instructions`; for example many destructive/tied forms list both a direct operation and a `MOVPRFX` plus operation sequence.

## State And Data

The state in this file is metadata state:

- Register ties are encoded in strings such as `Zop1.H|Ztied1.H`, `Zop.D|Ztied.D`, and `Zop2.S[*]|Ztied2.S[*]`. These ties are essential for destructive SVE instructions and for choosing whether a `MOVPRFX` can materialize a distinct destination.
- Predicate lane width is encoded as `Pg.B`, `Pg.H`, `Pg.S`, or `Pg.D`. This must match the element width in the intrinsic name and vector type.
- Scalar duplication is encoded with `[*]`, as in `Zop2.B[*]`, `Zop3.H[*]`, or tied variants. These appear heavily in `_n_` forms.
- Immediate bounds are data-driven. `imm_factor` for increment/decrement families is constrained to `1..=16`; lane indexes use bounds such as `0..=7`, `0..=3`, or `0..=1`; narrowing shift immediates use `imm2` with bounds tied to source/destination widths, such as `1..=8`, `1..=16`, or `1..=32`.
- Multi-vector tuple input appears in six records through `"Z multi-vector": "{ Zreg2.S, Zreg3.S }"` for x2 narrowing/conversion records.
- The `instructions` arrays encode both base mnemonics and variant forms such as reverse subtract (`SQSUBR`/`UQSUBR`), rounded shift right (`SQRSHLR`/`UQRSHLR`), arithmetic/logical shift right (`ASR`/`LSR`), and saturating add used to implement some scalar-subtract alternatives.

No mutable runtime state, global variables, or side-effecting APIs appear directly in this JSON slice.

## Dependencies

This chunk depends on the surrounding `stdarch` intrinsic generation pipeline to interpret the schema. Visible external dependencies include:

- SVE/SVE2 type names: `svbool_t`, `svint8_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svuint8_t`, `svuint16_t`, `svuint32_t`, `svuint64_t`, and tuple-like types such as `svint32x2_t` and `svuint32x2_t`.
- Scalar C integer types used by generated signatures: `int8_t`, `int16_t`, `int32_t`, `int64_t`, `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`.
- `enum svpattern`, used by `_pat` increment/decrement forms but not defined in this chunk.
- The generated-code consumer that understands register preparation strings such as `Zop1.S|Ztied1.S`, `Pg.H`, `Wtied`, `Xtied`, and `Z multi-vector`.
- The assembler/codegen side that maps instruction mnemonics including `UQADD`, `SQCADD`, `SQDECB`, `SQINCP`, `SQDMLALB`, `SQRDMLAH`, `SQRSHL`, `SQSHL`, `SQSHLU`, and `UQSUB` to actual AArch64 SVE/SVE2 lowering.

The file-level JSON array and adjacent chunks are also structural dependencies because the requested range begins and ends mid-object.

## Notable Families

`svqadd` at the start of the range covers the tail of unsigned saturating add widths. The visible complete records include `_u16` predicated forms and full `_u32`, `_u64`, and `_u8` groups. SVE unpredicated records use `UQADD`; SVE2 predicated records use `UQADD` with `_m`, `_x`, `_z` variants and `MOVPRFX` alternatives for merge/zeroing forms.

`svqcadd` covers signed saturating complex add for `s8`, `s16`, `s32`, and `s64`, with `imm_rotation` arguments and `SQCADD` instruction sequences.

`svqdecb/d/h/w`, `svqincb/d/h/w`, and their `_pat` forms encode saturating scalar or vector decrement/increment by current vector length. Scalar outputs use `Wtied` or `Xtied`; vector outputs use tied `Zop.*` registers. Their `imm_factor` is consistently constrained to `1..=16`.

`svqdecp` and `svqincp` operate on active predicate counts at byte/halfword/word/doubleword granularities. They use `SQDECP`/`UQDECP` and `SQINCP`/`UQINCP`, with scalar and vector forms represented by separate records.

The `svqdmlal*`, `svqdmlsl*`, and `svqdmull*` groups cover signed saturating doubling multiply-long accumulation, subtraction, and multiplication. Bottom/top-half suffixes (`b`, `t`, `bt`) are represented by distinct mnemonics such as `SQDMLALB`, `SQDMLALT`, `SQDMLALBT`, `SQDMLSLB`, `SQDMLSLT`, and `SQDMLSLBT`. Lane variants add constrained `imm_index` fields.

The `svqdmulh`, `svqrdmulh`, `svqrdmlah`, and `svqrdmlsh` families encode high-half saturating multiply and rounded multiply accumulate/subtract variants. Scalar-duplicated `_n_` forms use `Zop3.*[*]`; lane forms constrain `imm_index` by element width.

`svqrshl` and `svqshl` are the largest shift families in this slice. They include signed and unsigned vector shift-count forms, scalar duplicated shift-count forms, and predicated `_m`/`_x`/`_z` variants. The instruction lists show direct saturating shifts (`SQRSHL`, `UQRSHL`, `SQSHL`, `UQSHL`) plus right-shift helper forms (`SQRSHLR`, `UQRSHLR`, `SQSHLR`, `UQSHLR`, `SRSHR`, `URSHR`, `ASR`, `LSR`) for scalar/immediate-shaped cases.

`svqshlu` covers signed input to unsigned saturating left shift using `SQSHLU`, with predicated forms for signed element widths.

The narrowing families `svqrshrnb`, `svqrshrnt`, `svqrshrunb`, `svqrshrunt`, `svqshrnb`, `svqshrnt`, `svqshrunb`, and `svqshrunt` encode bottom/top insertion and signed-to-unsigned variants. Their immediate argument is usually `imm2` with range tied to the narrowing amount.

`svqsub` closes the range and is the largest single root here. It covers scalar-duplicated `_n_`, predicated, and unpredicated signed and unsigned saturating subtract forms across 8-, 16-, 32-, and 64-bit widths. The instruction metadata includes `SQSUB`/`UQSUB`, reverse subtract variants `SQSUBR`/`UQSUBR`, and some `SQADD` alternatives for signed scalar forms.

## Risks And Edge Cases

- The requested first line, 129319, is inside `svqadd[_u16]_m`; the record actually starts at line 129309. A line-only reader would miss its `SIMD_ISA`, `name`, `arguments`, and `return_type`.
- The requested last line, 145454, is inside `svqsub[_u8]_z`; the record continues through line 145473. A line-only reader would miss the predicate register, architecture, and instruction list for that final record.
- Multiple instruction sequences per intrinsic are intentional. Treating the `instructions` array as a single mandatory sequence would lose direct-vs-`MOVPRFX` alternatives and reverse-subtract alternatives.
- Tied register strings carry semantic meaning. Simplifying `Zop1.H|Ztied1.H` to `Zop1.H` would change destructive operand constraints.
- Predicate width mismatches are easy to introduce because the same intrinsic family repeats over `.B`, `.H`, `.S`, and `.D`; the JSON relies on exact register strings rather than deriving them dynamically in this slice.
- `_pat` records expose an `enum svpattern pattern` argument without explicit preparation metadata. The downstream generator must know how pattern arguments are encoded or supplied implicitly.
- `imm_rotation` arguments for complex operations are visible without explicit min/max metadata in this chunk. Their validity likely depends on generator rules or Arm ACLE constraints outside this range.
- Lane index bounds vary by element width. For example, some 16-bit lane forms use `0..=7`, 32-bit use `0..=3`, and 64-bit use `0..=1`; copying constraints between widths would silently corrupt API validation.
- Multi-vector records use x2 source operands packed as `{ Zreg2.S, Zreg3.S }`. These depend on tuple/vector packing rules outside this chunk.
- The chunk is generated data. Manual edits risk breaking consistency across the repeated signed/unsigned, width, predicate, scalar, and lane variants.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `svqadd[_u16]_m` and the earlier `svqadd` records, including signed or lower-width variants not fully visible here.
- The following chunk contains the remainder of `svqsub[_u8]_z` and likely subsequent intrinsic families after saturating subtract.
- The file-level JSON array opening/closing structure is outside this chunk.
- Definitions of all SVE/SVE2 vector aliases, tuple types, and `enum svpattern` are outside this data file.
- The parser/generator that consumes `Arguments_Preparation`, immediate constraints, and `instructions` is not visible in this slice.
- Architecture feature mapping for `"SVE"` versus `"SVE2"` and `"A64"` is handled elsewhere.
- Exact validation rules for `imm_rotation` and pattern arguments are not encoded locally for the affected records.


### chunk_18fe1dc0c4c9_0010 lines 145455-161686

# Chunk Research: chunk_18fe1dc0c4c9_0010

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 145455-161686

## Scope

This chunk is a JSON data segment from the Rust `stdarch` ARM intrinsic metadata table. It describes SVE and SVE2 intrinsic records used by verification and intrinsic-test tooling. The range starts inside the tail of `svqsub[_u8]_z`, then contains complete records from `svqsubr[_n_s16]_m` through `svrsubhnt[_u16]`, and ends inside the `Arguments_Preparation` map for `svrsubhnt[_u32]`.

The visible records are data-only metadata. They define no Rust functions directly and contain no executable code, but each record acts as an API contract for an intrinsic name, typed arguments, return type, architecture availability, operand/register preparation, immediate constraints, and expected instruction sequences.

Major intrinsic families visible in the complete records include:

- Saturating reverse subtract: `svqsubr` scalar-immediate and vector forms for signed and unsigned integer lanes, with `_m`, `_x`, and `_z` predication variants.
- Saturating narrowing/extracting conversions: `svqxtnb`, `svqxtnt`, `svqxtunb`, and `svqxtunt`.
- Rounding add/subtract high-narrow bottom/top forms: `svraddhnb`, `svraddhnt`, `svrsubhnb`, and the start of `svrsubhnt`.
- Bit and byte/order manipulation: `svrax1`, `svrbit`, `svrev`, `svrev_b*`, `svrevb`, `svrevd`, `svrevh`, and `svrevw`.
- Predicate first-fault read: `svrdffr` and `svrdffr_z`.
- Reciprocal and reciprocal-square-root estimates/steps: `svrecpe`, `svrecps`, `svrecpx`, `svrsqrte`, and `svrsqrts`.
- Reinterpret casts across SVE vector element types: `svreinterpret_<dest>[_<src>]`.
- Floating rounding modes: `svrinta`, `svrinti`, `svrintm`, `svrintn`, `svrintp`, `svrintx`, and `svrintz`.
- Rounding shift and rounding shift-right families: `svrshl`, `svrshr`, `svrshrnb`, `svrshrnt`, and `svrsra`.

## APIs And Data Defined

Each complete intrinsic entry is a JSON object with the common schema:

- `SIMD_ISA`: mostly `SVE2`, with some `SVE` records for base SVE operations such as `svrbit`, `svrdffr`, floating reciprocal operations, reinterpret casts, reverse operations, and floating rounding.
- `name`: the public intrinsic spelling pattern, including bracketed type suffix placeholders and predication suffixes.
- `arguments`: ordered C-style ACLE argument types, such as `svbool_t pg`, `svint16_t op1`, `int16_t op2`, or `uint64_t imm3`.
- `return_type.value`: the intrinsic result type.
- `Arguments_Preparation`: operand constraints and lowering hints, primarily register classes like `Zop1.H`, `Ztied1.S`, `Pg.D`, `Pop.B`, `Preg1`, or immediate bounds.
- `Architectures`: all visible records list `A64`.
- `instructions`: expected instruction mnemonics or instruction sequences, except for `svreinterpret_*` records, which intentionally omit an instruction list because they are type reinterpretations.

The chunk exposes 576 visible `name` lines. Of those, the final `svrsubhnt[_u32]` record is incomplete in this range; the preceding 575 named records are complete after the initial partial tail record.

Important record groups and instruction mappings:

- `svqsubr` maps signed forms to `SQSUBR`/`SQSUB` and unsigned forms to `UQSUBR`/`UQSUB`. Scalar-immediate forms use register splat markers such as `Zop2.H[*]`; vector forms use plain `Zop2.H`/`.S`/`.D`/`.B`.
- `_m` variants generally include an inactive/tied destination operand or tied first operand and may list `MOVPRFX` before the arithmetic instruction. `_x` variants usually tie live operands and may include alternate direct instruction sequences. `_z` variants typically use untied input registers and `MOVPRFX` plus the operation to materialize zeroing behavior.
- `svqxtnb`/`svqxtnt` use `SQXTNB`/`SQXTNT` or `UQXTNB`/`UQXTNT`; signed-to-unsigned narrowing uses `SQXTUNB`/`SQXTUNT`. Top-half forms take an `even` vector tied as `Ztied.B`, `Ztied.H`, or `Ztied.S`.
- `svraddhnb`/`svraddhnt` and `svrsubhnb`/`svrsubhnt` map to `RADDHNB`, `RADDHNT`, `RSUBHNB`, and `RSUBHNT`. `_n_` forms splat scalar operands with `[*]`; top-half forms tie the `even` input.
- `svrbit` uses `RBIT` under predication, while `svrev*` variants use `REV`, `REVB`, `REVD`, `REVH`, or `REVW` depending on element grouping and return type. Predicate reverse forms use `Pop.*` preparation rather than `Zop.*`.
- `svrecpe`/`svrsqrte` floating variants map to `FRECPE`/`FRSQRTE`; unsigned `u32` predicated variants map to `URECPE`/`URSQRTE`. `svrecps` and `svrsqrts` map to `FRECPS` and `FRSQRTS`.
- `svreinterpret_*` records define type-level casts among `f16`, `f32`, `f64`, signed integer, and unsigned integer vector types. They have no `Arguments_Preparation` or `instructions` field in the visible schema.
- `svrshl` vector and scalar-immediate forms map to `SRSHL`/`URSHL`; `svrshr` immediate predicated forms map to `SRSHR`/`URSHR`; `svrshrnb`/`svrshrnt` map to `RSHRNB`/`RSHRNT`; `svrsra` maps to `SRSRA`/`URSRA`.

## Control Flow

There is no runtime control flow inside this JSON chunk. Control flow is implicit in how external tooling parses the array:

1. The whole `arm_intrinsics.json` file is parsed as a list of intrinsic records.
2. Each record's `name`, argument list, return type, `SIMD_ISA`, and `Architectures` fields select the intrinsic signature and target feature requirements.
3. `Arguments_Preparation` tells the test or verifier how to bind typed operands to architectural operand classes, including predicate lanes, tied destination/source registers, inactive vectors, splatted scalar operands, and immediates.
4. `instructions` lists one or more acceptable instruction patterns for code generation or checking. Some entries use multi-instruction forms such as `MOVPRFX` plus an operation to model predicated merge/zero behavior.
5. Reinterpret records bypass instruction matching because their semantics are type-level bitcasts rather than explicit SVE instructions.

The visible `_m`, `_x`, and `_z` suffixes encode predication policy. In this metadata, that policy appears through argument shape and register preparation rather than through procedural branches.

## State And Data Effects

The chunk itself has no mutable state. Its data affects downstream generated tests and verification expectations:

- Vector lane state is modeled through types and register classes: `.B`, `.H`, `.S`, and `.D` correspond to 8-, 16-, 32-, and 64-bit element widths.
- Predicate state is modeled with `svbool_t` arguments prepared as `Pg.*`, `Pop.*`, or `Preg1`, depending on whether the instruction consumes vector predicates or predicate registers directly.
- Tied operands such as `Zop1.H|Ztied1.H`, `Zinactive.S|Ztied.S`, and `Ztied.B` are part of the expected register-allocation state for instructions whose destination must alias an input or preserve inactive lanes.
- Scalar-immediate splats are modeled by registers with `[*]`, such as `Zop2.S[*]`, meaning the scalar argument is prepared as a replicated vector operand for instruction matching.
- Immediate state is constrained with `minimum` and `maximum` fields. Visible shift counts use width-specific bounds, for example 1-8 for byte lanes, 1-16 for halfword lanes, 1-32 for word lanes, and 1-64 for doubleword lanes. Narrowing shift counts use the destination-width ranges such as 1-8, 1-16, or 1-32.
- The chunk distinguishes base `SVE` and `SVE2`; consumers must not treat all records in this range as requiring the same target feature.

## Dependencies

Known local consumers and metadata dependencies:

- `sources/rust/library/stdarch/crates/intrinsic-test/src/arm/json_parser.rs` defines the serde field mapping for keys such as `SIMD_ISA` and `Arguments_Preparation`.
- `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs` includes `intrinsics_data/arm_intrinsics.json` for ARM intrinsic verification.
- `sources/rust/library/stdarch/ci/intrinsic-test.sh` passes `intrinsics_data/arm_intrinsics.json` to the `intrinsic-test` binary in CI.
- `sources/rust/library/stdarch/vendor.yml` lists `intrinsics_data/arm_intrinsics.json`, indicating this file is vendored/generated upstream data.
- Correct interpretation depends on Arm ACLE/SVE naming conventions, SVE/SVE2 instruction semantics, and the parser's model of register-preparation strings such as `Zop`, `Ztied`, `Zinactive`, `Pg`, `Pop`, and `Preg1`.

No Rust module, macro, or function is defined by this JSON range directly; the file is an input to tools that generate or validate behavior elsewhere.

## Risks And Invariants

- The requested line range is not a standalone JSON fragment. It starts inside `svqsub[_u8]_z` and ends inside `svrsubhnt[_u32]`, so chunk-local JSON parsing will fail unless adjacent lines are included.
- The schema is mostly regular but not uniform. `svreinterpret_*` records omit instruction and argument-preparation fields, while normal instruction records include them. A consumer must allow these deliberate absences.
- `SIMD_ISA` alternates between `SVE` and `SVE2` within the chunk. Incorrectly bulk-tagging the range as SVE2-only would overconstrain base-SVE intrinsics.
- Tied-register alternatives are semantically important. Removing `Ztied*` alternatives or choosing the wrong tied operand can make generated assembly checks reject valid code or accept invalid lowering.
- `_m`, `_x`, and `_z` variants often share source and return types but differ in inactive-lane behavior and permitted instruction sequences. Deduplicating them by signature alone would lose behavior.
- Several `_x` and `_z` records list instruction alternatives that look reversed or duplicated at a glance, especially `SQSUBR`/`SQSUB`, `UQSUBR`/`UQSUB`, and `MOV`/`REVD` combinations. These should be treated as intentional expected encodings unless checked against the upstream generator.
- Immediate bounds are width-sensitive. Off-by-one changes to `minimum` or `maximum` would silently change which intrinsic calls are considered valid in tests.
- Predicate and vector reverse records use distinct register-preparation namespaces (`Pop.*`, `Preg1`, `Zreg*.Q`, `Zop.*`). A generic parser that assumes only `Zop`/`Pg` operands would miss valid entries.
- This is vendored metadata. Manual edits risk diverging from upstream Arm intrinsic definitions unless regenerated through the expected vendoring path.

## Unresolved Cross-Chunk References

- Previous chunk: required to complete the leading `svqsub[_u8]_z` record, including its `name`, `arguments`, `return_type`, and first part of `Arguments_Preparation`.
- Previous chunk: likely contains the preceding `svqsub` family, needed to compare `svqsub` and `svqsubr` symmetry across all signed/unsigned widths and predication suffixes.
- Next chunk: required to complete `svrsubhnt[_u32]`, whose line-range-visible content stops after `op1` register preparation at line 161686.
- Next chunk: required for the remaining `svrsubhnt[_u64]` record and any following `svr*` intrinsic families, to verify whether the `hnb`/`hnt` signed and unsigned groups are complete and symmetric.
- External parser behavior is outside this chunk; exact validation rules for optional `instructions`, optional `Arguments_Preparation`, immediate constraints, and register-preparation grammar must be checked in `json_parser.rs` and related intrinsic-test code.


### chunk_f2d931212540_0011 lines 161687-177366

# Chunk Research: chunk_f2d931212540_0011

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 161687-177366

## Scope

This chunk is a JSON metadata slice from the Arm intrinsics database used by `stdarch` generation. The range begins in the tail of the preceding `svrsubhnt[_u32]` record, contains 474 visible `name` entries, and ends at the separator/header for the next record after `svstnt1w_scatter[_u64base]_offset[_u64]`. All visible entries target `Architectures: ["A64"]`; 318 visible entries are tagged `SIMD_ISA: "SVE"` and 156 are tagged `SIMD_ISA: "SVE2"`.

The records describe intrinsic APIs, argument and return type signatures, abstract register binding requirements in `Arguments_Preparation`, and expected instruction mnemonics. This file has no executable control flow itself; the effective control flow is how the downstream generator iterates each object and converts schema fields into Rust/C intrinsic declarations, target feature gating, argument validation, and instruction test expectations.

## API Families Covered

The visible APIs are all SVE/SVE2 `sv*` intrinsics. Major families:

- `svrsubhnt[_u64]`: SVE2 reverse subtract high-narrow top variant. The chunk also starts with the tail of the preceding `svrsubhnt[_u32]` record.
- `svsbclb` / `svsbclt`: SVE2 subtract with carry long bottom/top for unsigned 32- and 64-bit lanes, with scalar `_n_` and vector forms.
- `svscale`: SVE floating-point scale for `f16`, `f32`, and `f64`, including vector exponent and scalar `_n_` exponent forms, each with `_m`, `_x`, and `_z` predication variants.
- `svsel`: SVE predicate-controlled select for predicates, floats, signed ints, and unsigned ints across `b/h/s/d` lane widths.
- `svset2`, `svset3`, `svset4`: SVE tuple element replacement APIs for tuple arities 2, 3, and 4 over float, signed, and unsigned element types. These entries have signatures and architecture tags but no explicit `instructions` field in this chunk.
- `svsetffr`: SVE first-fault-register state setter with no arguments and `void` return.
- `svshllb` / `svshllt`: SVE2 signed/unsigned shift-left-long bottom/top with immediate shift amounts and widening return types.
- `svshrnb` / `svshrnt`: SVE2 shift-right-narrow bottom/top with immediate shift amounts. The top forms consume an `even` vector tied to the output.
- `svsli`, `svsra`, `svsri`: SVE2 shift/insert and shift-accumulate families with immediate operands and tied accumulator/destination operands.
- `svsm4e`, `svsm4ekey`: SVE2 SM4 crypto round/key instructions over `svuint32_t`.
- `svsplice`: SVE predicate-guided splice for float, signed, and unsigned vector types.
- `svsqadd`: SVE2 signed saturating add of signed input into unsigned destination forms, including scalar `_n_` and vector inputs, with `_m`, `_x`, and `_z` predication.
- `svsqrt`: SVE floating-point square root for `f16`, `f32`, and `f64` in `_m`, `_x`, and `_z` predication forms.
- `svst1`: SVE contiguous stores for base pointer plus predicate/data, including vector-numbered `vnum` addressing and scatter forms with base vectors, scalar offsets, vector indices, and vector offsets.
- `svst1b`, `svst1h`, `svst1w`: SVE narrow stores for wider vector data into byte/half/word memory elements, with scatter and `vnum` variants.
- `svst2`, `svst3`, `svst4`: SVE structure stores for tuple data, including `vnum` variants.
- `svstnt1`: SVE non-temporal contiguous store and `vnum` variants.
- `svstnt1_scatter`, `svstnt1b_scatter`, `svstnt1h_scatter`, partial `svstnt1w_scatter`: SVE2 non-temporal scatter stores. The chunk ends before the full `svstnt1w_scatter` family is complete.

Instruction mnemonics visible in this chunk include `RSUBHNT`, `SBCLB`, `SBCLT`, `FSCALE`, `SEL`, `SETFFR`, `SSHLLB`, `USHLLB`, `SSHLLT`, `USHLLT`, `SHRNB`, `SHRNT`, `SLI`, `SM4E`, `SM4EKEY`, `SPLICE`, `UQADD`, `USQADD`, `FSQRT`, `SSRA`, `USRA`, `SRI`, `ST1B`, `ST1H`, `ST1W`, `ST1D`, `ST2*`, `ST3*`, `ST4*`, and non-temporal `STNT1*`.

## Schema And Generation Semantics

Each full object normally follows this structure:

- `SIMD_ISA`: feature grouping, primarily `SVE` or `SVE2`.
- `name`: intrinsic name template. Bracketed fragments encode overloaded type suffixes and addressing variants, for example `svst1_scatter_[s64]index[_u64]`.
- `arguments`: ordered API parameters with C ACLE-style types such as `svbool_t`, `svuint64_t`, `svfloat32_t`, pointer types, and scalar immediates.
- `return_type`: `value` is either a vector/predicate/tuple type or `void` for stores/state setters.
- `Arguments_Preparation`: maps API arguments or derived expressions to operand/register classes. This is present for instruction-backed operations, but is absent from tuple `svset2/3/4` records.
- `Architectures`: all visible records are `A64`.
- `instructions`: one or more expected instruction sequences. Some records offer both a direct instruction and a `MOVPRFX` plus instruction sequence for tied/predicated destructive encodings.

Notable operand/register conventions visible here:

- Predicate arguments use `Pg.B`, `Pg.H`, `Pg.S`, or `Pg.D`, matching lane element width.
- Vector operands use width-specific `Z...` classes such as `Zop1.B`, `Zop2.H`, `Zdata.S`, `Zbases.D`, and `Zoffsets.D`.
- Tied destination/input operands use `Ztied`, `Ztied1`, or mixed alternatives such as `Zop1.S|Ztied1.S`. These guide lowering where the architectural instruction overwrites one source or may require a prefix move.
- Scalar base pointers bind to `Xbase`; scalar offsets or scaled indices bind to `Xoffset`; `vnum`-derived contiguous-store offsets bind to `Xindex`.
- Scalar duplicated vector operands in `_n_` forms bind with `[*]`, for example `Zop2.H[*]` or `Zop3.D[*]`.
- Derived preparation keys encode address scaling directly, for example `index * 4`, `index * 8`, `indices * 2`, `indices * 8`, `vnum * svcntw()`, and `vnum * svcntd()`.

## Control Flow Interpretation

The downstream generation path likely performs a linear pass over this JSON array. For each complete record in this chunk, it should:

1. Read `SIMD_ISA` and `Architectures` to decide availability and target gating.
2. Parse the intrinsic `name` template to derive exposed function names, overloaded suffixes, addressing mode naming, and type-specific variants.
3. Parse the ordered `arguments` and `return_type` to emit function signatures or to validate an existing signature surface.
4. Use `Arguments_Preparation` to bind each source-level argument, or derived address expression, to the register role expected by the instruction template.
5. Use `instructions` to generate expected assembly patterns or tests. Multiple instruction arrays represent accepted alternatives, not sequential control branches at source API level.

The `_m`, `_x`, and `_z` suffixes are an important generation-time branch point:

- `_m` and `_x` forms often allow either a direct destructive instruction or `MOVPRFX` plus operation, with source/destination tied as `Zop1.*|Ztied1.*`.
- `_z` forms generally require `MOVPRFX` first and do not use the same tied `op1` binding, because inactive lanes are zeroed.
- Store families do not return values and do not use tied output state. Their control-flow relevance is address-mode selection from the intrinsic name and `Arguments_Preparation`.

Tuple `svset2/3/4` entries are likely handled specially by the generator because they have no `instructions` or `Arguments_Preparation`; they describe tuple mutation APIs rather than direct one-instruction assembly checks in this JSON.

## State And Side Effects

Most non-store entries are pure vector/predicate transforms from the API perspective, with state encoded only in operand bindings. The main exceptions:

- `svsetffr` writes architectural SVE first-fault-register state via `SETFFR`; it has no arguments and returns `void`.
- `svst1*`, `svst2*`, `svst3*`, `svst4*`, `svstnt1*`, and scatter variants write memory and return `void`.
- Non-temporal store forms (`svstnt1*`) have cache/memory-system semantics beyond an ordinary store and must stay correctly distinguished from `svst1*`.
- Predicated store forms only store active lanes under `pg`, with lane width determined by `Pg.*` and data register width.

Important implicit state carried by metadata:

- Immediate ranges for shifts are part of validation state. `svshll*` allows shifts from 0 to element-width-minus-one; `svshr*` and `svsri*` use 1 through element width; `svsli*` uses 0 through element-width-minus-one; `svsra*` uses 1 through element width.
- Narrowing/top operations preserve or merge "even" lanes through tied operands such as `Ztied.B`, `Ztied.H`, and `Ztied.S`.
- Address calculations are encoded declaratively in keys, not in a separate field. For example `index * 2` for halfword scatter, `index * 4` for word scatter, `index * 8` for doubleword scatter, and `vnum * svcnt*()` for vector-numbered contiguous stores.

## Dependencies

Visible dependencies include:

- Arm ACLE type names: `svbool_t`, `svfloat16_t`, `svfloat32_t`, `svfloat64_t`, signed/unsigned SVE vector types, tuple types such as `svuint32x4_t`, and scalar C integer/float pointer types.
- AArch64/SVE/SVE2 architectural features and instruction mnemonics. Every record in the range lists `A64`; SVE2-only instruction families must not be exposed under plain SVE gating.
- The stdarch intrinsic data schema: consumers must understand `SIMD_ISA`, bracketed `name` templates, `arguments`, `return_type.value`, `Arguments_Preparation`, `Architectures`, and `instructions`.
- Register-role vocabulary used by the generator or test harness: `Pg.*`, `Zop*.*`, `Zdata.*`, `Zbases.*`, `Zindices.*`, `Zoffsets.*`, `Ztied*.*`, `Xbase`, `Xoffset`, and `Xindex`.
- Helper naming or expression semantics for `svcntb()`, `svcnth()`, `svcntw()`, and `svcntd()` in `vnum` address preparation.

## Risks

- The chunk boundaries split JSON object context. Line 161687 starts inside the previous `svrsubhnt[_u32]` object, and line 177366 is the opening separator for the next object. Any per-chunk parser that expects standalone JSON will fail unless it expands to object boundaries.
- Tuple `svset2/3/4` records omit `Arguments_Preparation` and `instructions`. A generator path that assumes these fields always exist for all records would mishandle this family.
- Some store entries repeat identical instruction alternatives, for example contiguous `svst1` and many `vnum` forms list the same `ST1*` mnemonic twice. This may be intentional to cover addressing encodings, but a naive de-duplicator could accidentally erase expected test multiplicity or addressing-mode distinctions.
- Address scaling is embedded in string keys such as `index * 4` and `indices * 8`. Consumers relying on ad hoc string matching are vulnerable to spelling drift and must distinguish scalar `index`/`offset` from vector `indices`/`offsets`.
- Predicate lane width must match data/address vector width. Scatter records combine `Pg.S`/`Zbases.S` for 32-bit base vectors and `Pg.D`/`Zbases.D` for 64-bit base vectors; mismatches would produce invalid assembly expectations.
- `_m`, `_x`, and `_z` forms share many signatures but have different tied-register and `MOVPRFX` expectations. Treating them as spelling-only variants can break zeroing or merging semantics.
- SVE vs SVE2 gating is mixed in a contiguous alphabetical-ish region. Store families are mostly SVE, but non-temporal scatter stores and arithmetic narrowing/crypto families are SVE2. Any range-based or family-prefix-only gate inference is risky.
- Pointer signedness and element width matter in scatter/narrow stores. Many pairs differ only by `int8_t *` versus `uint8_t *` or signed versus unsigned data vector type while mapping to the same instruction mnemonic.

## Unresolved Cross-Chunk References

- The chunk begins after the `name` and most fields for `svrsubhnt[_u32]`; only its tail is visible. The preceding chunk is needed to describe that API completely.
- The chunk ends immediately before the rest of the `svstnt1w_scatter` family. The next chunk is needed for `svstnt1w_scatter[_u64base_s64]`, `_u64base_u64`, and vector-index/offset forms, if present.
- Earlier `svrsubhnb` / `svrsubhnt` related records likely establish the full signed/unsigned and bottom/top pattern for reverse-subtract high-narrow operations.
- Later store chunks likely continue non-temporal scatter widths beyond word stores and may include additional `STNT1W`/`STNT1D` variants that complete the addressing-mode matrix.
- The schema definition and generator code are outside this chunk. In particular, exact semantics of bracketed name templates, duplicate instruction arrays, missing `instructions` on tuple setters, and register role strings must be confirmed against the stdarch data generator.


### chunk_a4a65986fb03_0012 lines 177367-193646

# Chunk Research: chunk_a4a65986fb03_0012

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 177367-193646

## Scope

This chunk is a generated-style JSON metadata segment for Arm SVE/SVE2 intrinsics in `stdarch`. It contains intrinsic records, not Rust implementations. The visible API surface is the set of Arm C intrinsic names, argument lists, return types, register-preparation metadata, architecture tags, and candidate instruction mnemonics consumed by stdarch verification and intrinsic-test tooling.

The requested range starts inside the `Arguments_Preparation` map for `svstnt1w_scatter[_u64base]_offset[_u64]`, whose full record begins before line 177367. It ends inside the `instructions` array for `svzip1[_s32]`, whose instruction mnemonic and closing object continue after line 193646. Between those partial boundary records, the chunk exposes 561 visible `SIMD_ISA` records: 359 tagged `SVE` and 202 tagged `SVE2`. All visible architecture tags are `A64`.

## API Families

The first complete records continue SVE2 non-temporal scatter stores for 32-bit words: `svstnt1w_scatter...` forms using `svbool_t pg`, vector bases or scalar base pointers, signed/unsigned 64-bit indices or offsets, and signed/unsigned data vectors. These records encode memory-side intrinsics returning `void` and map base, index/offset, data, and predicate operands to AArch64/SVE registers.

Most of the early and middle chunk is subtract metadata. `svsub...` and `svsubr...` cover floating, signed integer, and unsigned integer vector subtraction and reverse subtraction across 8/16/32/64-bit lanes where applicable. The records include vector-vector forms and `_n_` scalar-immediate-like operand forms, with predication suffixes `_m`, `_x`, and `_z`. Instruction alternatives include `SUB`, `SUBR`, `FSUB`, `FSUBR`, `ADD`, `FADD`, and `MOVPRFX` sequences depending on lane type, predication mode, scalar duplication, and operand order.

SVE2 widening/narrowing subtract families appear next: `svsubhnb`, `svsubhnt`, `svsublb`, `svsublbt`, `svsublt`, `svsubltb`, `svsubwb`, and `svsubwt`. These records distinguish signed and unsigned instruction mnemonics such as `SSUBLB`, `USUBLB`, `SSUBLT`, `USUBLT`, `SSUBWB`, and `USUBWT`, with `_n_` scalar variants where present. Return types widen or narrow relative to input lane widths according to the family name.

The chunk also includes SVE2 dot/matrix style integer operations: `svsudot...`, `svusdot...`, lane variants, and `svusmmla[_s32]`. These use `SUDOT`, `USDOT`, and `USMMLA` instruction metadata and generally combine signed/unsigned 8-bit data into signed 32-bit accumulators. Lane forms carry indexed vector operand preparations such as `Zop2.B[*]`.

Table and permutation families include `svtbl`, `svtbl2`, `svtbx`, `svtrn1`, `svtrn2`, `svuzp1`, `svuzp2`, and the beginning of `svzip1`. Tuple table lookups use two-vector tuple argument types for `svtbl2`; transpose/unzip/zip families cover floating, signed, unsigned, and predicate boolean element widths, including quadword forms like `svtrn1q...`, `svtrn2q...`, `svuzp1q...`, and `svuzp2q...`.

Other visible API groups are `svtmad`, `svtsmul`, and `svtssel` floating-point helper families; `svundef`, `svundef2`, `svundef3`, and `svundef4` constructors for undefined SVE vector and tuple values; signed/unsigned/predicate unpack operations `svunpkhi...` and `svunpklo...`; unsigned saturating add `svuqadd...`; predicate-generating loop comparisons `svwhilege`, `svwhilegt`, `svwhilele`, `svwhilelt`; SVE2 read/write hazard predicate generators `svwhilerw` and `svwhilewr`; first-fault register write `svwrffr`; and SVE2 rotate/xor `svxar[_n_*]` forms.

## Control Flow

There is no executable control flow in this JSON slice. The only sequencing is data order: records are sorted lexicographically by intrinsic family and variant, moving from `svstnt1w...` through `svsub...`, `svt...`, `svu...`, `svwhile...`, `svxar...`, and into `svzip1...`.

Runtime or test-time control flow is external. `crates/intrinsic-test/src/arm/json_parser.rs` deserializes the file into `JsonIntrinsic` records, filters Neon for that test path, strips bracket notation from names, parses C-like argument and return type strings, and converts `Arguments_Preparation` entries into register or immediate constraints. `crates/stdarch-verify/tests/arm.rs` includes this JSON and compares documented intrinsic signatures against Rust stdarch functions.

## State and Data Semantics

Each intrinsic record encodes metadata state:

- `SIMD_ISA` selects `SVE` or `SVE2`, which controls feature gating expectations.
- `name` uses Arm ACLE bracket notation, for example `svsub[_n_u32]_x`; consumers commonly remove `[` and `]` to compare against Rust-side names.
- `arguments` are C signature fragments such as `svbool_t pg`, `svuint32_t op1`, `uint32_t op2`, or tuple types like `svuint8x2_t`.
- `return_type.value` is either a vector/predicate/tuple type or `void`.
- `Arguments_Preparation` maps semantic argument names or derived operands such as `indices * 4` to register classes like `Pg.S`, `Zop1.S`, `Zop2.S[*]`, `Xbase`, or tied forms such as `Zop1.S|Ztied1.S`.
- `instructions` gives one or more legal instruction sequences, often including `MOVPRFX` alternatives for zeroing, merging, or tied-destination forms.

The `_m`, `_x`, and `_z` predication suffixes are reflected in register preparation. Merging forms tend to tie the first operand/result, zeroing forms use `MOVPRFX` sequences, and `_x` forms allow broader alternatives because inactive lanes are architecturally unconstrained. Scalar `_n_` variants often prepare the scalar as a lane-broadcast source such as `Zop2.H[*]`, `Zop2.S[*]`, or `Zop2.D[*]`.

## Dependencies

This data depends on the Arm ACLE intrinsic naming scheme, SVE/SVE2 type names, AArch64 register class conventions, and Arm instruction mnemonics. The JSON file is listed in `sources/rust/library/stdarch/vendor.yml`, included by `stdarch-verify`, and parsed by intrinsic-test support code. The chunk itself has no imports, but its schema must continue matching the serde structs that expect fields such as `SIMD_ISA`, `name`, `arguments`, `return_type`, `Arguments_Preparation`, `Architectures`, and optional `instructions`.

The register-preparation strings are not self-validating in this file. Their meaning is supplied by downstream parser and test logic plus Arm architecture documentation. Likewise, the instruction arrays document acceptable lowering patterns but do not implement lowering inside this JSON.

## Risks

The main risk is generated-data drift: an incorrect type string, lane width suffix, tied-register annotation, predicate width, or instruction alternative can make signature verification or generated intrinsic tests disagree with Arm documentation and Rust wrappers. Because many families differ only by lane width, signedness, or predication mode, copy-generation mistakes are easy to miss in review.

Boundary records are incomplete in this chunk. Any per-file report must merge adjacent chunks before claiming full coverage of `svstnt1w_scatter[_u64base]_offset[_u64]` or `svzip1[_s32]`.

Several records intentionally list multiple instruction alternatives, including algebraically related substitutions such as `SUB` versus `ADD`, `FSUB` versus `FADD`, and `SUBR`/`FSUBR` alternatives. Consumers must interpret these as acceptable codegen/test patterns, not as ordered executable behavior.

`svundef*` records have no `instructions` or `Arguments_Preparation`; this appears intentional because they model undefined vector values rather than a concrete instruction. Parsers and validators must allow these optional fields.

## Unresolved Cross-Chunk References

The full record for `svstnt1w_scatter[_u64base]_offset[_u64]` begins before line 177367. This chunk only includes the tail of its `Arguments_Preparation`, `Architectures`, and `instructions` fields.

Earlier `svstnt1w` scatter variants and the preceding store-family context are outside the lower boundary. They are needed to confirm whether all base/index/offset combinations are represented consistently.

The `svzip1[_s32]` record continues after line 193646. This chunk includes its name, arguments, return type, register preparation, architecture tag, and start of the `instructions` array, but not the visible `ZIP1` mnemonic or closing object.

Later `svzip1` variants, including at least `svzip1[_s64]` and likely the rest of the signed/unsigned/predicate family, are outside the upper boundary.


### chunk_b2b86224e3c6_0013 lines 193647-210627

# Chunk Research: chunk_b2b86224e3c6_0013

Source: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 193647-210627

## Scope

This chunk is a JSON data slice from the oversized ARM intrinsics metadata file. It contains 622 visible `"name"` entries: 47 SVE entries and 575 Neon entries. The chunk begins inside the previous SVE `svzip1[_s32]` record's instruction tail, then contains complete SVE `svzip1`/`svzip2` records, then a large contiguous Neon alphabetical range from `vaba_s16` through the start of `vcmla_rot180_laneq_f16`.

The slice ends mid-record. `vcmla_rot180_laneq_f16` is visible only through the beginning of its `arguments` array, so its return type, preparation, architecture, and instruction metadata must be resolved in the next chunk.

## APIs Covered

SVE ZIP APIs:

- `svzip1[_s64]`, `svzip1[_s8]`, `svzip1[_u16]`, `svzip1[_u32]`, `svzip1[_u64]`, `svzip1[_u8]`
- `svzip1_b16`, `svzip1_b32`, `svzip1_b64`, `svzip1_b8`
- `svzip1q[_f16]`, `svzip1q[_f32]`, `svzip1q[_f64]`, signed integer `q` forms, and unsigned integer `q` forms
- `svzip2` equivalents for floating, signed, unsigned, boolean, and `q` forms

Neon absolute difference and absolute value APIs:

- `vaba_*`, `vabaq_*` accumulating absolute difference forms mapping to `SABA`/`UABA`
- `vabal_*`, `vabal_high_*` widening accumulating absolute difference forms mapping to `SABAL`/`UABAL` and high-half `SABAL2`/`UABAL2`
- `vabd_*`, `vabdq_*`, scalar `vabdd_f64`, `vabdh_f16`, `vabds_f32`
- `vabdl_*`, `vabdl_high_*` widening absolute difference forms mapping to `SABDL`/`UABDL` and `SABDL2`/`UABDL2`
- `vabs_*`, `vabsq_*`, scalar `vabsd_s64`, `vabsh_f16`

Neon add and horizontal-add APIs:

- `vadd_*`, `vaddq_*`, scalar `vaddd_*`, `vaddh_f16`
- Polynomial add forms map to `EOR`, not `ADD`
- `vaddhn_*`, `vaddhn_high_*` narrowing add forms
- `vaddl_*`, `vaddl_high_*` widening add forms
- `vaddlv_*`, `vaddlvq_*`, `vaddv_*`, `vaddvq_*` across-lane and pairwise reductions
- `vaddw_*`, `vaddw_high_*` widening add-with-wide-accumulator forms

Neon crypto, min/max, bitwise, and select APIs:

- AES round helpers: `vaesdq_u8`, `vaeseq_u8`, `vaesimcq_u8`, `vaesmcq_u8`
- Floating absolute min/max: `vamax_*`, `vamaxq_*`, `vamin_*`, `vaminq_*`
- Bitwise AND: `vand_*`, `vandq_*`
- Boolean combine: `vbcaxq_*`
- Bit clear: `vbic_*`, `vbicq_*`
- Bit select: `vbsl_*`, `vbslq_*`, covering float, polynomial, signed, and unsigned return types

Neon complex and comparison APIs:

- Complex add rotations: `vcadd_rot90_*`, `vcadd_rot270_*`, plus `q` forms
- Absolute compare families: `vcage*`, `vcagt*`, `vcale*`, `vcalt*`
- Equality compare families: `vceq*` and compare-to-zero `vceqz*`
- Greater/equal and greater-than families: `vcge*`, `vcgez*`, `vcgt*`, `vcgtz*`
- Less/equal and less-than families: `vcle*`, `vclez*`, `vclt*`, `vcltz*`
- Count leading sign/zero bits: `vcls*`, `vclz*`
- Complex multiply-accumulate start: `vcmla_f16`, `vcmla_f32`, lane and laneq variants, and `vcmla_rot180_*` through the partial `vcmla_rot180_laneq_f16`

## Control Flow

There is no executable control flow in this chunk. Each top-level object is a declarative intrinsic record with the same general schema:

- `SIMD_ISA`
- `name`
- `arguments`
- `return_type`
- `Arguments_Preparation`
- `Architectures`
- `instructions`

Downstream control flow is implied by consumers of this JSON: a generator can iterate entries, map `name` plus argument and return types to Rust/C intrinsic signatures, use `Arguments_Preparation` to choose register classes and lane constraints, gate APIs by `Architectures`, and map each API to the listed instruction mnemonic sequence.

## State And Data Model

The chunk has no mutable runtime state. The important state is metadata state:

- SVE records use scalable vector types such as `svint64_t`, `svuint16_t`, `svbool_t`, `svfloat32_t`, and map operands to `Zop1.*`/`Zop2.*` register preparations. The suffix in the register class (`B`, `H`, `S`, `D`, `Q`) encodes element width.
- Neon records use fixed-width vector, scalar, polynomial, and floating types such as `int16x4_t`, `uint8x16_t`, `poly64x1_t`, `float16x8_t`, `float64_t`, and `uint32_t`.
- Return metadata is always represented as an object with a `value` field when the complete record is visible.
- Operand mapping commonly uses `Vn`, `Vm`, and destination/accumulator `Vd`; scalar forms use `Dn`/`Dm`, `Sn`/`Sm`, or `Hn`/`Hm`.
- Lane forms include integer bounds in `Arguments_Preparation.lane`. Visible bounds include `0..1` for `f16` lane forms, `0..0` for some two-lane `f32` forms, and `0..1` for `laneq_f32` forms.

Architecture coverage is mixed:

- SVE ZIP records are A64-only.
- Many base Neon integer and 32-bit float vector records include `v7`, `A32`, and `A64`.
- Many scalar, 64-bit float, compare-to-zero, AES, and complex arithmetic records are limited to `A32`/`A64` or A64-only depending on type and instruction form.
- Within this slice, visible architecture tags appear 249 times for `v7`, 313 times for `A32`, and 621 times for `A64`; the count is lower than visible names because the last record is incomplete in this chunk.

## Dependencies

This metadata depends on the ARM intrinsic schema used by `stdarch` generation and on the surrounding file for complete JSON validity. Important external concepts embedded in the data are:

- ARM SVE and Neon type naming conventions.
- ARM instruction mnemonics such as `ZIP1`, `ZIP2`, `SABA`, `UABA`, `FABD`, `FABS`, `ADD`, `EOR`, `AESD`, `AESE`, `AESIMC`, `AESMC`, `FCADD`, `CMEQ`, `FCMGE`, `FCMGT`, `CLS`, `CLZ`, and `FCMLA`.
- Register preparation conventions such as `Vn.8B`, `Vm.4S`, `Vd.2D`, `Zop1.S`, and scalar `Dn`/`Sm`/`Hn`.
- Immediate validation rules for lane arguments.

## Risks

- Boundary risk: the chunk begins and ends inside records. A per-file report or parser must merge adjacent chunks to avoid treating the leading instruction tail or trailing partial `vcmla_rot180_laneq_f16` as standalone complete records.
- Type-to-register risk: some polynomial and bit-select APIs intentionally use byte register preparations even when the logical types are `poly16`, `poly64`, floats, signed integers, or unsigned integers. Consumers must not infer register shape only from the high-level type string.
- Mnemonic mismatch risk: polynomial `vadd_p*` uses `EOR`, comparisons use signed/unsigned/floating variants (`CMGE` vs `CMHS`, `CMGT` vs `CMHI`, `FCM*`), and absolute comparisons use `FACGE`/`FACGT`. A generator that normalizes names too aggressively can select the wrong instruction.
- Architecture-gating risk: similar-looking APIs differ across `v7`, `A32`, and `A64`. Scalar `d`/`s`/`h` forms and many 64-bit float forms are not equivalent to the vector forms' architecture coverage.
- Lane-bound risk: lane and laneq forms encode different legal lane ranges, and `vcmla_laneq_f32` is unusual in this chunk because its `instructions` list contains `DUP` with an empty second string instead of a plain `FCMLA` entry. Consumers must preserve multi-step or anomalous instruction arrays.
- Return-mask risk: comparison APIs return unsigned integer mask types, not boolean types, including scalar masks such as `uint64_t` and vector masks such as `uint16x8_t`.

## Unresolved Cross-Chunk References

- The leading lines belong to the preceding `svzip1[_s32]` record, which starts before line 193647.
- The partial trailing `vcmla_rot180_laneq_f16` record continues after line 210627 and needs the next chunk for complete argument, return, register, architecture, and instruction data.
- The broader `vcmla_rot*` family continues after this chunk, so rotations other than the visible base and `rot180` forms should be reconciled with the following chunk.
- The source file's top-level JSON array delimiters and full schema context are outside this chunk.


### chunk_75b55c167d23_0014 lines 210628-227203

# Chunk Research: chunk_75b55c167d23_0014

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 210628-227203

## Scope and Boundaries

This chunk covers a contiguous slice of the Arm intrinsic metadata JSON. It is not a standalone JSON unit: line 210628 starts inside the argument list for `vcmla_rot180_laneq_f16`, whose `SIMD_ISA`, `name`, and first three arguments are in the previous chunk, and line 227203 stops inside `vfmlslq_laneq_low_f16`, before its `instructions` mnemonic and closing record.

Within the requested lines, the visible records are all Neon intrinsics. The chunk has 569 visible `name` fields plus the tail of the preceding `vcmla_rot180_laneq_f16` record. Every visible complete or partial record in this span declares `Architectures`, and the architecture distribution visible here is A64 for all 570 visible record/fragments and A32 for 283 of them.

## APIs Covered

The slice contains metadata records for these Neon API families:

- Complex floating multiply-accumulate: `vcmla_*` and `vcmlaq_*`, including rotations `rot90`, `rot180`, and `rot270`, scalar-lane and vector-lane forms, and `f16`, `f32`, and some q-form `f64` variants. Most map to `FCMLA`; one visible `vcmla_rot180_laneq_f32` entry has `instructions` beginning with `DUP` and an empty second string, which looks like a data anomaly or multi-step placeholder.
- Population count: `vcnt_*` and `vcntq_*` for `p8`, `s8`, and `u8`, mapping to `CNT`.
- Vector construction and lane movement: `vcombine_*`, `vcopy_lane_*`, `vcopy_laneq_*`, `vcopyq_lane_*`, `vcopyq_laneq_*`, and `vcreate_*`. These use register composition metadata and instructions such as `DUP`, `INS`, and `UNUSED`.
- Numeric conversion: a large `vcvt*` block covering vector, scalar, half, single, double, q-vector, high-half, fixed-point `*_n_*`, and explicit rounding families. Rounding variants include nearest/away (`vcvta*`), toward minus infinity (`vcvtm*`), nearest/ties (`vcvtn*`), and toward plus infinity (`vcvtp*`), plus signed and unsigned conversions. Instructions visible include `FCVTAS`, `FCVTAU`, `FCVTMS`, `FCVTMU`, `FCVTNS`, `FCVTNU`, `FCVTPS`, `FCVTPU`, `FCVTZS`, `FCVTZU`, `SCVTF`, `UCVTF`, `FCVTN`, `FCVTN2`, `FCVTL`, `FCVTL2`, `FCVTXN`, `FCVTXN2`.
- Floating division: `vdiv_*`, `vdivh_f16`, and `vdivq_*`, mapping to `FDIV`.
- Dot product: `vdot_*`, `vdot_lane_*`, `vdot_laneq_*`, and q forms for signed and unsigned 8-bit dot-product accumulation into 32-bit lanes, mapping to `SDOT` or `UDOT`.
- Duplication and scalar extraction: `vdup_lane_*`, `vdup_laneq_*`, `vdup_n_*`, `vdupq_lane_*`, `vdupq_laneq_*`, `vdupq_n_*`, plus scalar-size aliases `vdupb_*`, `vduph_*`, `vdups_*`, and `vdupd_*`. These primarily use `DUP` and register/lane preparation.
- Bitwise exclusive-or: `veor_*` and `veorq_*` for signed, unsigned, and polynomial vector types, mapping to `EOR`; `veor3q_*` maps to `EOR3` and is A64-only.
- Vector extract: `vext_*` and `vextq_*`, mapping to `EXT` with immediate lane/index arguments.
- Fused multiply-add: `vfma_*`, `vfmaq_*`, scalar-lane aliases `vfmah_*`, `vfmas_*`, `vfmad_*`, and `_n`, `_lane`, `_laneq` variants, mapping primarily to `FMLA` or scalar `FMADD`.
- Half-precision long fused multiply-add/subtract: `vfmlal_*`, `vfmlalq_*`, `vfmlsl_*`, and the beginning of `vfmlslq_*`. These widen `float16` operands into `float32` accumulators and use `FMLAL`, `FMLAL2`, `FMLSL`, or `FMLSL2` depending on low/high half and add/subtract form.

## Record Shape and Data Flow

Each intrinsic record is declarative metadata rather than executable control flow. The common fields are:

- `SIMD_ISA`: always `Neon` in this chunk.
- `name`: the exported intrinsic name.
- `arguments`: C-style intrinsic parameter strings such as vector operands, scalar immediates, lane immediates, and accumulator operands.
- `return_type.value`: the C-style result vector or scalar type.
- `Arguments_Preparation`: per-argument lowering hints, usually a target architectural register class and sometimes immediate bounds.
- `Architectures`: one or both of `A32` and `A64`.
- `instructions`: a list of instruction mnemonic alternatives or lowering steps.

The implicit generation flow for this data is: parse a record, derive the API signature from `name`, `arguments`, and `return_type`, validate immediate constraints from `Arguments_Preparation`, gate availability with `Architectures`, then map the intrinsic to the instruction mnemonic list. There are no local branches or functions in the JSON itself; control flow exists in downstream consumers that interpret these records.

## State and Constraints

The primary state encoded in the chunk is operand layout:

- Register bindings distinguish source and destination roles, for example `Vn`, `Vm`, and `Vd`, with element layouts such as `.8B`, `.4H`, `.2S`, `.4S`, `.2D`, and scalar lane forms like `.H`, `.S`, or `.D`.
- Accumulator-style APIs, especially `vcmla*`, `vfma*`, `vfmlal*`, and `vfmlsl*`, commonly bind argument `r` to `Vd`, showing destructive destination/update semantics in the architectural instruction model.
- Lane immediates carry explicit `minimum` and `maximum` bounds. Bounds vary by source vector width and element size: examples include one-lane-only scalar forms with maximum `0`, half-lane ranges such as `0..1`, four-lane ranges such as `0..3`, and eight-lane ranges such as `0..7`.
- Fixed-point conversion APIs use an immediate argument commonly named `n`, with bounds defined in `Arguments_Preparation`.
- Some `vcombine`/`vcreate` records use `UNUSED` register markers for operands or output components that are construction-only metadata rather than direct instruction operands.

## Dependencies

This chunk depends on the wider `arm_intrinsics.json` schema and the downstream stdarch generator that understands field names such as `Arguments_Preparation`, `Architectures`, and `instructions`. It also depends on Arm Neon type and instruction naming conventions:

- C intrinsic vector/scalar types including `float16x4_t`, `float16x8_t`, `float32x2_t`, `float32x4_t`, `float64x1_t`, `float64x2_t`, `int*`, `uint*`, and `poly*` vector forms.
- Arm instruction mnemonics including `FCMLA`, `CNT`, `DUP`, `INS`, `FCVT*`, `SCVTF`, `UCVTF`, `FDIV`, `SDOT`, `UDOT`, `EOR`, `EOR3`, `EXT`, `FMLA`, `FMADD`, `FMLAL`, `FMLAL2`, `FMLSL`, and `FMLSL2`.
- Architecture feature interpretation for A32 versus A64, including A64-only scalar and newer instructions such as some `f64`, `EOR3`, scalar conversion, and dot-product forms.

## Risks and Anomalies

- The chunk boundaries split records. Any automated per-chunk analysis must avoid treating this range as valid standalone JSON and must merge boundary context from adjacent chunks.
- `vcmla_rot180_laneq_f32` visibly lists `instructions` as `["DUP", ""]` rather than the expected `FCMLA` pattern used by nearby complex multiply records. This may be intentional multi-step lowering, an incomplete placeholder, or a data error requiring cross-check against the adjacent complete source record and generator behavior.
- Destructive accumulator register mappings can be easy to misread. For `vfmlal*` and `vfmlsl*`, argument `a` sometimes maps to `Vd.*` while `r` also maps to `Vd.*`, reflecting instruction encoding rather than independent source registers.
- Architecture lists are mixed across families. Many conversion and scalar q/d/h forms are A64-only while broad vector forms include A32 and A64; consumers must not infer availability from name prefix alone.
- Lane bounds are duplicated per intrinsic and are a likely source of off-by-one bugs, especially across `_lane` versus `_laneq`, scalar versus q-vector, and low/high half variants.
- `UNUSED` register markers in construction records need explicit handling by downstream code; treating them as real architectural registers would generate incorrect operands.

## Unresolved Cross-Chunk References

- The beginning of `vcmla_rot180_laneq_f16` is outside this chunk. The previous chunk must provide its `SIMD_ISA`, `name`, full first three arguments, and opening record context.
- The closing `instructions` list and terminator for `vfmlslq_laneq_low_f16` are outside this chunk. The next chunk must confirm its mnemonic, expected to be `FMLSL` from the visible low-half pattern.
- The following `vfmlslq_low_f16` record starts after this chunk and is needed to complete the q-form low/high/low-lane family summary.
- The apparent `DUP`/empty-instruction anomaly for `vcmla_rot180_laneq_f32` should be checked against adjacent `vcmla_rot180_*` records and any generator normalization rules elsewhere in the repository.


### chunk_d8761ecf6911_0015 lines 227204-243676

# Chunk Research: chunk_d8761ecf6911_0015

Source: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`  
Line range: 227204-243676

## Scope

This chunk is a generated/vendor-style JSON data segment for Arm NEON intrinsics in Rust's `stdarch` library. It is not Rust source code and defines no functions, methods, modules, or executable statements. The records are intrinsic metadata consumed by verification and intrinsic-test tooling.

The line range starts inside the tail of the previous `vfmlslq_laneq_low_f16` record, then contains 573 visible `"name"` entries from `vfmlslq_low_f16` through `vluti4q_lane_s16_x2`. It ends inside the `instructions` list for `vluti4q_lane_s16_x2`; the next record, `vluti4q_lane_s8`, begins after this chunk.

Major visible intrinsic groups:

- `vfmlslq_low_f16` and `vfms*`: fused multiply-subtract and widening multiply-subtract forms for half, single, and double precision, including scalar, vector, lane, `laneq`, `_n`, and `q` variants.
- `vget*`: high-half, low-half, scalar lane extraction, and `q` lane extraction for float, signed integer, unsigned integer, and polynomial vector types.
- `vhadd*` and `vhsub*`: signed and unsigned halving add/subtract across 8-, 16-, and 32-bit lane widths, both 64-bit and 128-bit vector forms.
- `vld1*` through `vld4*`: single-structure and multi-structure load families, including duplicate loads, ordinary loads, lane loads, `q` forms, and `_x2`/`_x3`/`_x4` structure-return forms.
- `vldap1*`: AArch64 LDAP1 lane loads for 64-bit float, polynomial, signed, and unsigned types in 1-lane and 2-lane vector forms.
- `vldrq_p128`: 128-bit polynomial scalar load metadata.
- `vluti2*` and the first `vluti4*` records: AArch64 table lookup intrinsics with lane and `laneq` selectors for 8- and 16-bit element families.

## APIs And Data Surface

Each complete record describes one public Arm intrinsic by a common schema:

- `SIMD_ISA`: all visible complete records use `"Neon"`.
- `name`: the intrinsic identifier, such as `vld1q_u8_x4` or `vfmsq_laneq_f32`.
- `arguments`: C/ACLE-style argument declarations, including vector types, scalar element types, pointer types, aggregate vector tuple types, and `const int` immediates.
- `return_type.value`: the declared return type. Load multi-structure records return tuple-like vector aggregate types such as `uint8x16x4_t`; lane-load records return the updated source vector type.
- `Arguments_Preparation`: operand constraints for verification, including register class/shape strings like `Vd.4S`, `Vn.8H`, `Vm.2D`, `Vt.16B`, scalar registers like `Sd`, `Dn`, and pointer register `Xn`.
- `Arguments_Preparation` immediate bounds: lane or index operands carry `minimum`/`maximum` ranges, for example `vget_lane_u8` uses 0-7, `vgetq_lane_u8` uses 0-15, 64-bit one-lane forms use 0-0, and `vluti2*_laneq_*` uses wider index ranges than `*_lane_*`.
- `Architectures`: architecture availability tags such as `v7`, `A32`, and `A64`.
- `instructions`: expected instruction mnemonics, including `FMLSL`, `FMLS`, `FMSUB`, `DUP`, `UMOV`, `SMOV`, `SHADD`, `UHADD`, `SHSUB`, `UHSUB`, `LD1`, `LD1R`, `LD2`, `LD2R`, `LD3`, `LD3R`, `LD4`, `LD4R`, `LDAP1`, `LDR`, `LUTI2`, and `LUTI4`.

The data is part of the `stdarch` verification surface. Nearby tooling includes `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs`, which includes this JSON and compares it against Rust-side intrinsic declarations, and `sources/rust/library/stdarch/ci/intrinsic-test.sh`, which passes `intrinsics_data/arm_intrinsics.json` to the `intrinsic-test` binary for non-x86 targets.

## Control Flow

There is no local runtime control flow in this JSON chunk. The effective control flow is in external consumers that parse the full JSON array:

- A JSON parser loads the complete file as a list of intrinsic records. This chunk alone is not parseable because the requested line range starts and ends inside records.
- Verification code maps each record by intrinsic name and compares names, signatures, return types, architecture availability, and expected instruction coverage against Rust declarations.
- Intrinsic-test generation can use `arguments`, immediate bounds, register preparation metadata, and expected instructions to construct compile-time or runtime tests.
- For lane and index forms, consumers must enforce the `minimum`/`maximum` constraints so generated tests and Rust APIs only use legal immediate values.
- For load families, consumers must account for pointer arguments and structure-return records; there is no executable pointer handling in the JSON itself.

Within the data, family ordering is mechanical: scalar/vector operation families appear before extract/halving arithmetic, then the load families progress from `vld1` to `vld4`, then acquire-style `vldap1`, polynomial 128-bit load, and lookup-table intrinsics.

## State Represented

The chunk represents declarative intrinsic state rather than mutable program state:

- Signature state: intrinsic names, argument arity, argument ordering, scalar/vector/pointer/aggregate types, and return types.
- Operand-mapping state: the intended Arm operand register shapes and register roles for each argument, including destination/source vector registers, pointer base register `Xn`, tuple components such as `vn.val[0]` and `vn.val[1]`, and lane/index immediates.
- Architecture state: whether each intrinsic is available on `v7`, `A32`, `A64`, or only a subset. Many newer FP64, LDAP1, LUTI2, and LUTI4 forms are A64-only; many 8/16/32-bit NEON forms include `v7`, `A32`, and `A64`.
- Instruction-selection state: the expected assembly mnemonic family for each intrinsic. Some high-level names map to different mnemonics by element width or form, for example `vget_lane_*` uses `SMOV` for signed extraction and `UMOV` for unsigned/polynomial extraction, while many high/low extractors use `DUP`.
- Immediate-range state: lane or index ranges vary by vector width, element size, and lane source width. These ranges are critical for Rust const-generic or immediate validation.

## Dependencies

This chunk depends on the full surrounding JSON file for structural validity. The first visible lines are the closing `instructions` array from the previous record, and the last line is inside the `instructions` array for `vluti4q_lane_s16_x2`.

External dependencies visible from repository references:

- `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs` includes `../../../intrinsics_data/arm_intrinsics.json`, deserializes it with `serde_json`, and validates Rust intrinsic signatures against the metadata.
- `sources/rust/library/stdarch/ci/intrinsic-test.sh` passes this JSON to the `intrinsic-test` binary for Arm-related targets.
- `sources/rust/library/stdarch/vendor.yml` lists `intrinsics_data/arm_intrinsics.json`, indicating the file is treated as vendored/generated reference data.
- Correctness depends on the upstream Arm intrinsic documentation/data source and on the parser schema matching keys such as `SIMD_ISA`, `Arguments_Preparation`, `Architectures`, and `instructions`.
- The Rust-side intrinsic declarations, type parser, and skip lists in `stdarch-verify` must understand all types in this chunk, including polynomial types, tuple vector types, half-precision types, and new LUTI/LDAP instruction families.

## Risks

- The line range is not a valid standalone JSON fragment. Any chunk-local parser will fail unless it reconstructs the omitted prefix/suffix from adjacent chunks.
- The chunk starts after the `vfmlslq_laneq_low_f16` name and arguments; only its trailing `FMLSL` instruction closure is visible here. A merged report must recover that previous record from the prior chunk.
- The chunk ends at the `LUTI4` instruction mnemonic for `vluti4q_lane_s16_x2`; the closing brackets/braces are outside this range. Its completion and the next `vluti4q_lane_s8` record are cross-chunk references.
- Mechanical families are highly repetitive. A single wrong register shape, architecture tag, instruction mnemonic, lane bound, or tuple component name could pass casual review but break verification or generate invalid Arm tests.
- Several intrinsic names map to instruction mnemonics that are not one-to-one with the name prefix, especially `vld*_f64` forms using `LD1` in some places, duplicate forms using `LD*R`, and signed versus unsigned extraction using `SMOV` versus `UMOV`. These require exact consumer expectations.
- Immediate bounds are semantic API constraints. Incorrect `lane` or `index` ranges would affect Rust compile-time validation and could produce illegal instructions.
- Pointer-load records encode only pointer type and base register metadata; alignment, aliasing, memory safety, and volatile/acquire semantics are handled outside this JSON.
- Newer A64-only records such as `vldap1*`, `vluti2*`, and `vluti4*` depend on consumer support for their mnemonics and type patterns. Missing parser/test support would appear as verification failures rather than local JSON errors.

## Unresolved Cross-Chunk References

- Previous chunk: required to identify and fully describe the record that ends at lines 227204-227209. The visible context indicates it is `vfmlslq_laneq_low_f16`, with `FMLSL`, `A32`/`A64`, lane range 0-7, and arguments involving `float32x4_t r`, `float16x8_t a`, `float16x8_t b`, and `const int lane`.
- Next chunk: required to close `vluti4q_lane_s16_x2` after line 243676 and to continue the `vluti4q_lane_*` family. Immediate following context shows `vluti4q_lane_s8` and `vluti4q_lane_u16_x2` continue after this range.
- Per-file synthesis should compare this chunk's `vld1`-`vld4` families with adjacent chunks for preceding multiply/widening records and following LUTI4/LUTI table records so family counts and architecture-tag patterns are not split incorrectly.


### chunk_11926dec4db9_0016 lines 243677-260395

# Chunk Research: chunk_11926dec4db9_0016

Source: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`  
Line range: 243677-260395

## Scope

This chunk is a data-only segment of the Arm stdarch intrinsic metadata table. It contains JSON objects for Neon intrinsics and does not define Rust code directly. The records describe intrinsic names, C-style argument signatures, return types, operand/register preparation, supported architectures, and target instruction mnemonics consumed by downstream stdarch generation tooling.

The requested range starts inside the closing `instructions` block for `vluti4q_lane_s16_x2`, then continues through complete records from `vluti4q_lane_s8` onward. It ends at the beginning of the `vpaddq_u32` record, so that final intrinsic is incomplete in this chunk.

Within the overlapped records, the visible API families are:

- LUTI4 table-lookup intrinsics: `vluti4q_lane_*` and `vluti4q_laneq_*`.
- Min/max and minNum/maxNum intrinsics: `vmax*`, `vmaxnm*`, `vmin*`, and `vminnm*`, including vector, scalar, pairwise, and across-vector reductions.
- Multiply-accumulate/subtract families: `vmla*`, `vmlal*`, `vmls*`, `vmlsl*`, including high-half, lane, laneq, scalar-by-vector, and widening variants.
- Matrix multiply accumulate: `vmmlaq_s32` and `vmmlaq_u32`.
- Move, duplicate, widen, and narrow families: `vmov*_n_*`, `vmovl*`, and `vmovn*`.
- Multiply families: `vmul*`, `vmull*`, polynomial `vmul*_p*`, and extended multiply `vmulx*`.
- Bitwise and negation families: `vmvn*`, `vneg*`, `vorn*`, and `vorr*`.
- Pairwise add/accumulate families: `vpadal*`, `vpadd*`, and `vpaddl*`; `vpaddq_u32` begins at the end of the requested range.

## APIs And Data Shape

Each complete intrinsic object in this chunk follows the same generator-facing schema:

- `SIMD_ISA`: always `Neon` for the visible records.
- `name`: the exported intrinsic identifier, such as `vmaxq_f32`, `vmlal_lane_s16`, or `vmulxq_laneq_f64`.
- `arguments`: ordered C/ACLE-style argument declarations, including vector types, scalar types, and immediate lane/index arguments.
- `return_type.value`: the intrinsic result type.
- `Arguments_Preparation`: maps each argument or sub-field to either an architectural register view or an immediate bound.
- `Architectures`: one of `["v7", "A32", "A64"]`, `["A32", "A64"]`, or `["A64"]` for this range.
- `instructions`: a one-element instruction sequence for all parsed records in this span; mnemonics include `LUTI4`, `FMAX`, `SMAX`, `UMAX`, `FMIN`, `MLA`, `MLS`, `SMLAL`, `UMLAL`, `SMLSL`, `UMLSL`, `DUP`, `SSHLL`, `USHLL`, `XTN`, `FMUL`, `MUL`, `PMUL`, `SMULL`, `UMULL`, `PMULL`, `FMULX`, `MVN`, `FNEG`, `NEG`, `ORN`, `ORR`, `SADALP`, `UADALP`, `FADDP`, `ADDP`, `SADDLP`, and `UADDLP`.

The chunk overlaps 567 intrinsic records when parsed by JSON object source span. Because the first and last records are partial at the requested line boundaries, only adjacent chunks can supply their full object text.

## Control Flow

There is no executable control flow in this JSON chunk. The implied flow is in external tooling:

1. The generator reads each object in table order.
2. It maps `name`, `arguments`, and `return_type` into public intrinsic declarations and tests/docs metadata.
3. It uses `Arguments_Preparation` to select register classes, lane/index immediate constraints, vector element arrangements, and tuple element registers such as `vn.val[0]` and `vn.val[1]`.
4. It uses `Architectures` to gate generation for Armv7/AArch32/AArch64 availability.
5. It uses `instructions` to associate each intrinsic with one Arm instruction mnemonic or a generator pseudo-marker.

The table order is semantically useful for humans and generators because related overload groups are contiguous: min/max groups precede multiply-accumulate groups, move/widen/narrow groups precede multiply groups, and pairwise add groups begin near the end.

## State And Constraints

The state represented here is static intrinsic metadata rather than mutable runtime state.

Important visible constraints include:

- Architecture availability is per intrinsic. Many integer/vector operations are available for `v7`, `A32`, and `A64`; several scalar, double-precision, half-precision, pairwise, and newer operations are `A64` only; some half-precision vector floating operations are `A32` and `A64`.
- Lane and index arguments are explicit immediates with `minimum` and `maximum` bounds. Examples include LUTI4 `index` ranges of `0..0`, `0..1`, or `0..3`; lane forms with `lane` ranges of `0..1`, `0..3`, or `0..7`; and scalar double forms with a single valid lane `0..0`.
- Register preparation encodes vector widths and element shapes, such as `Vn.8B`, `Vn.4H`, `Vn.2S`, `Vn.2D`, `Vn.16B`, `Vn.8H`, `Vn.4S`, and scalar registers like `Hn`, `Sn`, and `Dn`.
- Widening/narrowing records change return width relative to inputs. Examples include `vmovl*` via `SSHLL`/`USHLL`, `vmovn*` via `XTN`, `vmlal*`/`vmlsl*` via long accumulate instructions, and `vmull*` via long multiply instructions.
- High-half variants use `*2` instruction mnemonics such as `SMLAL2`, `UMLAL2`, `SMLSL2`, `UMLSL2`, `SMULL2`, `UMULL2`, `PMULL2`, `SSHLL2`, `USHLL2`, and `XTN2`.
- The visible `vmla_*`, `vmlaq_*`, `vmls_*`, `vmlsq_*`, and related floating scalar-by-vector records include several `instructions` entries containing the literal `result`, which appears to be a generator pseudo-instruction or special lowering marker rather than an Arm mnemonic.

## Dependencies

This chunk depends on the surrounding `arm_intrinsics.json` file remaining a valid top-level JSON array. Because this range begins and ends inside objects, it cannot be parsed independently as complete JSON.

External dependencies are implicit:

- stdarch generation code must understand the `SIMD_ISA`, `Arguments_Preparation`, `Architectures`, and `instructions` schema.
- Type names such as `int8x8_t`, `float32x4_t`, `poly64x2_t`, and tuple forms such as `uint16x8x2_t` must match the Arm/ACLE type model used elsewhere in stdarch.
- Register notation such as `Vn.4S`, `Vm.8H`, `Da`, `Sn`, and `Vm.D[index]` must match the generator's operand/register parser.
- Immediate bounds in `Arguments_Preparation` must be enforced by generated intrinsic signatures, compile-time checks, or compiler builtins.
- Instruction names and architecture gates must match LLVM/backend support and Arm architectural availability.

## Risks

- The requested range starts mid-record at line 243677. A per-file merged report must include the previous chunk to reconstruct `vluti4q_lane_s16_x2` fully.
- The requested range ends mid-record at line 260395. A per-file merged report must include the next chunk to reconstruct `vpaddq_u32` and the following pairwise-add records.
- The schema is repetitive and mechanically generated. A single incorrect register arrangement, architecture list, return type, or immediate bound in one overload can compile into a wrong public intrinsic while looking consistent with nearby records.
- Lane/index bounds are safety-critical metadata. Incorrect maxima for `lane`, `laneq`, or LUTI4 `index` arguments would allow invalid immediate encodings or reject valid source programs.
- The `instructions: [["result"]]` records are unresolved in this chunk. If that marker is not handled consistently by the generator, it could be mistaken for a real instruction mnemonic or lose the intended lowering rule.
- Some instruction groups map several type families to the same bitwise instruction, such as `ORR`, `ORN`, and `MVN` using `.16B` register views for many element types. Consumers must preserve type-level API distinctions even when instruction selection is bitwise.
- Architecture gates vary within families. For example, some reduction and scalar forms are `A64` only while nearby vector forms support `v7`/`A32`; merging or deduplicating records by name prefix could accidentally broaden availability.

## Unresolved Cross-Chunk References

- Previous chunk: required to complete `vluti4q_lane_s16_x2`, including its name, arguments, return type, register preparation, architecture list, and the start of its `instructions` block.
- Previous chunk: required to understand the earlier LUTI4 family records that lead into the visible `vluti4q_lane_*` and `vluti4q_laneq_*` tail.
- Next chunk: required to complete `vpaddq_u32`, including its return type, register preparation, architecture list, and `ADDP` instruction mapping.
- Next chunk: likely continues the remaining `vpaddq_*` overloads and subsequent Neon intrinsic families, needed to confirm whether the pairwise-add family is complete and consistently gated.
- Generator code outside this JSON file: required to resolve the meaning of the pseudo `result` instruction marker and to confirm how lane/index immediates are enforced in generated Rust APIs.


### chunk_6a104bde9465_0017 lines 260396-277055

# Chunk Research: chunk_6a104bde9465_0017

Source: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 260396-277055

## Scope and Boundaries

This chunk covers a middle slice of the oversized ARM intrinsic metadata JSON. It begins inside the tail of a preceding `vpaddq_u32` entry, then contains 571 visible `name` fields from `vpaddq_u64` through `vreinterpret_p16_p8`. It also ends inside the `vreinterpret_p16_p8` entry, before that object is closed. Any exact per-entry count for the whole source object sequence therefore depends on adjacent chunks.

Every complete visible object follows the same schema:

- `SIMD_ISA`: always `Neon` in this chunk.
- `name`: C/ACLE-style intrinsic name.
- `arguments`: ordered signature strings.
- `return_type.value`: return type string.
- `Arguments_Preparation`: mapping from argument names, nested struct fields, or constants to architectural register lanes or immediate ranges.
- `Architectures`: one or more target gates, usually `v7`, `A32`, `A64`, or only `A64`.
- `instructions`: a list containing one instruction mnemonic for each intrinsic in this range.

## APIs and Intrinsic Families

The chunk is data, not executable code. The API surface it describes is a large run of NEON intrinsics:

- Pairwise arithmetic/reductions: `vpaddq_*`, `vpadds_f32`, `vpmax*`, `vpmaxnm*`, `vpmin*`, and `vpminnm*`, mapping to `ADDP`, `FADDP`, `FMAXP`, `FMAXNMP`, `SMAXP`, `UMAXP`, `FMINP`, `FMINNMP`, `SMINP`, and `UMINP`.
- Saturating absolute, add, subtract, negation: `vqabs*`, `vqadd*`, `vqsub*`, `vqneg*`, using signed `SQ*` and unsigned `UQ*` instruction variants.
- Saturating doubling multiply/accumulate/subtract families: `vqdmlal*`, `vqdmlsl*`, `vqdmulh*`, `vqrdmulh*`, `vqdmull*`, plus A64 scalar spellings such as `vqdmlalh_*`, `vqdmlals_*`, `vqdmulhh_*`, and `vqdmulhs_*`.
- Rounded saturating multiply-add/subtract families: `vqrdmlah*` and `vqrdmlsh*`, including scalar, vector, lane, laneq, and q-vector variants.
- Saturating shift and narrowing families: `vqrshl*`, `vqrshrn*`, `vqrshrun*`, `vqshl*`, `vqshlu*`, `vqshrn*`, and `vqshrun*`. Constant forms encode immediate ranges in `Arguments_Preparation.n`.
- Table lookup/extension: `vqtbl{1..4}*` and `vqtbx{1..4}*` over `p8`, `s8`, and `u8`, with multi-register table operands represented as `t.val[0]`, `t.val[1]`, etc.
- Rounded add high narrow: `vraddhn*` and `vraddhn_high*`.
- Bit/crypto-related singletons: `vrax1q_u64` and `vrbit*`.
- Reciprocal estimate/step/exponent: `vrecpe*`, `vrecps*`, `vrecpx*`, including float16/float32/float64, vector, q-vector, and scalar forms.
- Reinterpret casts: `vreinterpret_f16_*`, `vreinterpret_f32_*`, `vreinterpret_f64_*`, and the visible beginning of `vreinterpret_p16_*`. These map to `NOP` and rely on type/register metadata rather than a real instruction.

## Control Flow

There is no runtime control flow in this JSON chunk. Downstream code likely iterates the top-level array and branches by fields such as `name`, `Architectures`, `arguments`, `return_type`, and `instructions`.

The implicit control flow for consumers is:

1. Read each intrinsic object in array order.
2. Parse argument names and types from the signature strings.
3. Use `Arguments_Preparation` to bind each argument, lane constant, scalar, vector, or aggregate field to the expected ARM register class or immediate range.
4. Gate generation or tests using the `Architectures` array.
5. Emit or validate the named intrinsic against the single listed instruction mnemonic.

## State and Data Shape

The state encoded here is static intrinsic metadata. Important stateful relationships include:

- Vector width suffixes drive both Rust/C type names and register classes: examples include `.8B`, `.16B`, `.4H`, `.8H`, `.2S`, `.4S`, `.1D`, and `.2D`.
- Scalar variants use `Bn`, `Hn`, `Sn`, `Dn`, and destination-like `Sd`/`Dd` register names.
- Accumulate and high-narrow forms often bind an input/result accumulator to `Vd.*` via argument `a` or `r`, which is semantically different from plain source-only operands.
- Lane forms include `const int lane` with explicit `minimum`/`maximum`, commonly `0..3` for 4H/4S source lanes, `0..7` for 8H laneq forms, and `0..1` or `0..3` for S-lane forms.
- Immediate shift/narrow forms include `const int n` with element-size-dependent ranges. Narrowing right shifts commonly use `1..8`, `1..16`, or `1..32`; left shifts use `0..7`, `0..15`, `0..31`, or `0..63`.
- Table lookup aggregate operands use dotted keys such as `t.val[0]`; consumers must not assume `Arguments_Preparation` keys are only simple argument names.

## Dependencies

This chunk depends on shared conventions established outside the visible lines:

- The enclosing file must remain valid JSON array syntax. The line range itself is not standalone JSON because both boundaries cut through objects.
- Type names such as `int16x8_t`, `uint8x16x4_t`, `poly8x16_t`, `float16_t`, and `float64x2_t` must be understood by the stdarch generation pipeline.
- Architecture labels `v7`, `A32`, and `A64` must match the rest of the file and any generator-side feature mapping.
- Instruction mnemonics must be recognized by any generator/test logic that maps ACLE intrinsics to ARM instructions.
- `NOP` in reinterpret intrinsics depends on downstream handling as a bitcast or no-op conversion, not as an emitted assembly operation.

## Risks

- Boundary risk: this chunk starts after a `name` line for `vpaddq_u32` and ends before `vreinterpret_p16_p8` closes. Merged analysis must reconcile those partial entries with neighboring chunks.
- Register metadata is dense and easy to misinterpret. Destination/accumulator arguments are represented with `Vd.*`, `Sd`, or `Dd`, while ordinary operands use `Vn.*`/`Vm.*`; consumers that treat all arguments as independent sources may generate wrong forms.
- Lane and immediate constraints are correctness-critical. Losing `minimum`/`maximum` metadata would allow invalid constants for lane, laneq, shift, and narrowing intrinsics.
- Architecture gating is mixed even within one family. Many base vector forms are `v7`/`A32`/`A64`, but high-half, scalar, laneq, float64, `RAX1`, `TBL`/`TBX`, and several q/scalar forms are `A64` only.
- Reinterpret entries use `Arguments_Preparation` registers keyed by the input argument but often with destination-style `Vd.*` registers. A simple source-register interpretation may be misleading unless the generator already treats `NOP` reinterprets specially.
- Table lookup entries require aggregate register sequences (`Vn`, `Vn+1`, `Vn+2`, `Vn+3`). A parser that does not support dotted keys or plus-offset register notation will mishandle `vqtbl*` and `vqtbx*`.

## Unresolved Cross-Chunk References

- The previous chunk contains the beginning of the first partial entry visible here, likely `vpaddq_u32`, including its `SIMD_ISA` and `name`.
- The next chunk contains the remainder of `vreinterpret_p16_p8` and subsequent `vreinterpret` families.
- Any final per-file report should compare this run with adjacent `vp*`, `vq*`, `vr*`, and `vreinterpret*` chunks for naming consistency, especially around architecture availability and immediate range patterns.
- The generator code that consumes `arm_intrinsics.json` is outside this chunk; this report infers expected behavior from the schema but does not verify the implementation.


### chunk_81b0bf6cecaa_0018 lines 277056-294011

# Chunk Research: chunk_81b0bf6cecaa_0018

Source: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 277056-294011

## Scope

This chunk is a contiguous section of the generated Arm intrinsic metadata JSON used by Rust `stdarch`. It contains Neon intrinsic records encoded as JSON objects with fields such as `SIMD_ISA`, `name`, `arguments`, `return_type`, `Arguments_Preparation`, `Architectures`, and `instructions`.

The requested range starts inside the tail of the preceding `vreinterpret_p16_p8` object and ends inside the `vshlq_s64` object. Within the line range there are 647 visible `name` fields, of which 646 complete intrinsic objects end by line 294011; `vshlq_s64` is visible but its object continues into the next chunk.

The visible API families are:

- `vreinterpret_*`: 137 non-`q` bitcast/reinterpret intrinsics.
- `vreinterpretq_*`: 206 128-bit vector bitcast/reinterpret intrinsics.
- `vrev*`: 38 byte/halfword/word reverse intrinsics.
- `vrhadd*`: 12 rounded halving add intrinsics.
- `vrnd*`: 66 floating-point rounding intrinsics.
- `vrsh*`: 48 rounded shift and rounded shift-narrow intrinsics.
- `vrsqrt*`: 20 reciprocal square-root estimate/step intrinsics.
- `vrsra*`: 18 rounded shift-right-and-accumulate intrinsics.
- `vrsubhn*`: 12 rounded subtract-high-narrow intrinsics.
- `vscale*`: 5 floating-point scale intrinsics.
- `vset_lane*` and `vsetq_lane*`: 28 scalar lane insertion intrinsics.
- `vsha*`: 14 SHA1/SHA256/SHA512 crypto helper intrinsics.
- `vshl*`: 43 visible shift-left intrinsics, ending in the partial `vshlq_s64` object.

## APIs And Metadata Surface

Every complete visible entry describes one public intrinsic name and maps it to a Neon instruction mnemonic plus argument/register metadata. The chunk does not define Rust functions directly; it is source data consumed by generators that build architecture-specific intrinsic declarations, documentation, tests, or lowering tables.

The `vreinterpret*` and `vreinterpretq*` records form a large bitcast matrix across float, signed integer, unsigned integer, and polynomial vector types. Their instruction list is `NOP`, which encodes that these APIs are semantic reinterpretations rather than computational instructions. The `Arguments_Preparation` field still records the input vector shape, for example `Vd.4H`, `Vd.2S`, `Vd.1D`, `Vd.8B`, and their `q`-width equivalents.

The `vrev16`, `vrev32`, and `vrev64` families map single vector arguments named `vec` to `REV16`, `REV32`, or `REV64`. They cover signed, unsigned, polynomial, and floating vector element shapes where valid.

The arithmetic and shift families use operand names that mirror instruction encodings:

- `vrhadd_*` and `vrhaddq_*` take two vectors `a` and `b`, returning the same vector type. Signed variants map to `SRHADD`; unsigned variants map to `URHADD`.
- `vrshl_*`, `vrshlq_*`, and scalar `vrshld_*` take a value vector/scalar and signed shift-count vector/scalar. Signed variants map to `SRSHL`; unsigned variants map to `URSHL`.
- `vrshr_n_*`, `vrshrq_n_*`, `vrshrd_n_*`, `vrshrn_n_*`, and `vrshrn_high_n_*` introduce immediate `const int n` arguments with per-element-width minimum/maximum bounds. Narrowing variants map to `RSHRN` or `RSHRN2`.
- `vrsra_n_*`, `vrsraq_n_*`, and `vrsrad_n_*` combine accumulator-like destination operands with rounded right-shifted source operands, mapping signed forms to `SRSRA` and unsigned forms to `URSRA`.
- `vrsubhn_*` and `vrsubhn_high_*` narrow rounded high halves of subtract results, using `RSUBHN` or `RSUBHN2`.
- `vshl_n_*`, `vshlq_n_*`, `vshld_n_*`, and visible variable-shift `vshl*` entries map to `SHL`, `SSHL`, or related shift-left encodings depending on immediate versus per-lane shift count and signedness.

The floating-point rounding block maps `vrnd*` names to AArch64/AArch32 Neon `FRINT*` instructions. It includes vector, scalar, half-precision scalar (`Hn`), single scalar (`Sn`), double scalar (`Dn`), and `q` forms. The visible instruction mnemonics include `FRINT32X`, `FRINT32Z`, `FRINT64X`, `FRINT64Z`, `FRINTA`, `FRINTI`, `FRINTM`, `FRINTN`, `FRINTP`, `FRINTX`, and `FRINTZ`.

The reciprocal square-root records cover estimates and Newton-step helpers: `FRSQRTE`, `URSQRTE`, and `FRSQRTS`, with scalar and vector variants over f16/f32/f64 and unsigned u32 estimate forms.

The `vscale*` records are A64-only `FSCALE` vector intrinsics over f16/f32/f64 vector widths with integer scale operands of matching lane width.

The `vset_lane_*` and `vsetq_lane_*` records insert scalar `a` into vector `v` at immediate `lane`. Lane bounds are explicitly encoded in `Arguments_Preparation`, for example 0..7 for 8-lane halfword vectors and 0..15 for 16-lane byte vectors. Most map to `MOV`.

The SHA records map SHA round and schedule helper intrinsics to `SHA1C`, `SHA1H`, `SHA1M`, `SHA1P`, `SHA1SU0`, `SHA1SU1`, `SHA256H`, `SHA256H2`, `SHA256SU0`, `SHA256SU1`, `SHA512H`, `SHA512H2`, `SHA512SU0`, and `SHA512SU1`. SHA512 entries are A64-only; SHA1/SHA256 entries are visible for A32 and A64.

## Control Flow

There is no executable control flow in this JSON chunk. The effective control flow is generator-driven:

1. A consumer parses each object in the top-level JSON array.
2. It reads `name`, `arguments`, and `return_type` to construct an intrinsic API signature.
3. It reads `Arguments_Preparation` to validate register classes, element arrangements, scalar register forms, and immediate bounds.
4. It reads `Architectures` to gate generated APIs and tests by `v7`, `A32`, and/or `A64`.
5. It reads `instructions` to map each API to one or more backend instruction mnemonics or to `NOP` for pure reinterprets.

The order of records groups related overload families contiguously. Consumers that assume complete JSON objects must include context outside this requested range because both boundaries cut through objects.

## State

The chunk is declarative state, not mutable runtime state. Important state encoded in the records includes:

- Intrinsic identity: stable C/ACLE-style names such as `vreinterpretq_u8_s64`, `vrshrn_high_n_u32`, and `vsha256hq_u32`.
- Type state: vector/scalar argument and return types, including `float16_t`, `float32_t`, `float64_t`, integer vectors, unsigned vectors, and polynomial vectors.
- Register-shape state: architectural operand placements such as `Vn.8H`, `Vm.4S`, `Vd.2D`, `Qd`, `Qn`, `Sn`, `Dn`, `Hn`, `Rn`, and a few special notations like `32(Vd)`.
- Immediate constraint state: `const int n` and `const int lane` arguments carry minimum and maximum bounds that depend on element width and vector length.
- Availability state: `Architectures` varies across entries. Many integer/vector operations include `v7`, `A32`, and `A64`; many f64, scalar, SHA512, `FSCALE`, and FRINT32/64 forms are A64-only; some f16/f32 vector rounding and lane operations are A32/A64 without `v7`.
- Instruction mapping state: instruction mnemonics distinguish semantic families and signedness, for example `SRSHL` versus `URSHL`, `SRSRA` versus `URSRA`, `SRHADD` versus `URHADD`, and `FRSQRTE` versus `URSQRTE`.

## Dependencies

This chunk depends on the surrounding top-level JSON array in `arm_intrinsics.json`; by itself it is not a valid standalone JSON document because the requested range starts and ends inside objects.

External consumers are expected to understand the schema used across this file:

- `SIMD_ISA: "Neon"` classifies every visible complete object in this range.
- `arguments` is an ordered list of source-level typed parameters.
- `return_type.value` is the source-level return type.
- `Arguments_Preparation` maps parameter names to register classes or immediate bounds.
- `Architectures` is used for feature/target gating.
- `instructions` contains the backend instruction mnemonic sequence, represented as nested arrays.

The meaning of ACLE type names, Neon register arrangement strings, instruction mnemonics, and architecture tags depends on generator code and Arm architecture documentation outside this chunk. Rust-side type definitions, target-feature attributes, intrinsic declarations, and tests are generated or validated elsewhere in `stdarch`.

## Risks

- Boundary truncation is the main local risk. The first visible lines are only the tail of `vreinterpret_p16_p8`, and the final visible object `vshlq_s64` is incomplete at line 294011.
- `NOP` in the reinterpret block must be understood as a no-instruction bitcast. A consumer treating it as an emitted assembly mnemonic would generate incorrect code.
- Immediate bounds are part of the API contract. Incorrectly dropping `minimum`/`maximum` for `n` or `lane` would allow invalid compile-time constants or reject valid ones.
- Architecture gating is mixed at fine granularity. Assuming the whole range is uniformly `v7`/`A32`/`A64` would expose A64-only APIs on unsupported targets or hide valid A32/A64 forms.
- Register notation is not uniform. Consumers must handle vector arrangements, scalar FP registers, general register placeholders, `Qd`/`Qn`, and special forms such as `32(Vd)`.
- Signedness often changes only the instruction mnemonic or shift-count type. Similar names such as `vrshl_s32` and `vrshl_u32` should not be mechanically merged without preserving `SRSHL` versus `URSHL` semantics.
- SHA argument names encode algorithm state roles, not generic operand names. Reordering based only on type similarity would break instruction operand mapping.

## Unresolved Cross-Chunk References

- The full `vreinterpret_p16_p8` object starts before line 277056; this chunk sees only its architecture and `NOP` instruction tail.
- The `vshlq_s64` object continues after line 294011; its architecture list and instruction mapping are not complete inside the requested range.
- Additional `vshlq_*` variable-shift entries after `vshlq_s64` likely continue in the next chunk, so this chunk does not cover the whole `vshlq` family.
- The generator code that consumes this schema is outside the chunk; exact Rust emission, feature names, validation diagnostics, and test behavior require cross-file analysis.
- The top-level JSON delimiters and adjacent objects are outside the requested range, so standalone parsing must be done with the full source file rather than this excerpt.


### chunk_239b297768e9_0019 lines 294012-310240

# Chunk Research: chunk_239b297768e9_0019

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 294012-310240

## Scope

This chunk is a middle slice of the large ARM intrinsics metadata JSON used by Rust `stdarch`. It is not a standalone JSON document: it starts inside the `Architectures`/`instructions` tail of `vshlq_s64` and ends at the first two fields of `vsubl_s16`.

The visible complete records are all `SIMD_ISA: "Neon"` entries. They cover 481 visible `name` fields, including the tail of vector shifts, shift-right/narrow, shift-left/right-insert, SM3/SM4 crypto helpers, saturating unsigned add, square root, shift-right-accumulate, a large block of store intrinsics (`vst1*` through `vst4q*` plus `vstl1*` and `vstrq_p128`), and the beginning of subtract/narrow/widening-subtract families.

## APIs And Data Defined

Each record declares a C/Arm intrinsic signature and enough metadata for Rust-side verification/test tooling:

- `SIMD_ISA` selects the family; every complete record in this chunk is `Neon`.
- `name` is the intrinsic API name, for example `vshlq_s8`, `vshrn_high_n_s16`, `vsm3tt1aq_u32`, `vst1q_u8_x4`, `vsubhn_u64`, and `vsubl_high_u8`.
- `arguments` gives C-style argument declarations, including vector values, pointer destinations, structure wrappers such as `uint8x16x4_t val`, existing low-half accumulators such as `int8x8_t r`, and immediate arguments such as `const int n`, `const int lane`, or `const int imm2`.
- `return_type.value` gives the C return type. Most arithmetic/vector transform intrinsics return vector or scalar values; all store records return `void`.
- `Arguments_Preparation` maps argument names, or nested store fields like `val.val[0]`, to architectural register operands such as `Vn.8H`, `Vm.4S`, `Vd.8B`, `Vt.16B`, `Vt2.4H`, `Xn`, `Dn`, `Dm`, `Hn`, and `Qt`. Immediate metadata is represented as inclusive `minimum`/`maximum` bounds.
- `Architectures` records target tags such as `v7`, `A32`, and `A64`; some entries are A64-only or A32/A64-only.
- `instructions` lists the expected assembly mnemonic or mnemonic family, usually one nested single-string list.

Major complete API families visible in the chunk:

- Shift and narrow: `vshr_n_*`, `vshrd_n_*`, `vshrq_n_*`, `vshrn_n_*`, and A64-only high-half `vshrn_high_n_*`, mapping to `SSHR`, `USHR`, `SHR`, `SHRN`, and `SHRN2`.
- Shift-insert and shift-right-insert: `vsli_n_*`, `vslid_n_*`, `vsliq_n_*`, `vsri_n_*`, `vsrid_n_*`, and `vsriq_n_*`, including polynomial, signed, and unsigned variants mapped to `SLI` or `SRI`.
- SM3/SM4 crypto: `vsm3partw1q_u32`, `vsm3partw2q_u32`, `vsm3ss1q_u32`, `vsm3tt{1,2}{a,b}q_u32`, `vsm4ekeyq_u32`, and `vsm4eq_u32`, all A64-only.
- Saturating unsigned add: `vsqadd_*`, scalar-shaped `vsqaddb_u8`, `vsqaddh_u16`, `vsqadds_u32`, `vsqaddd_u64`, and vector `vsqaddq_*`, mapped to `USQADD`.
- Floating square root: scalar/vector `vsqrt*_f16`, `vsqrt*_f32`, and `vsqrt*_f64`, mapped to `FSQRT`.
- Shift-right-accumulate: `vsra_n_*`, `vsrad_n_*`, and `vsraq_n_*`, mapped to signed or unsigned `SSRA`/`USRA`.
- Stores: 142 `vst1*` records, 56 each of `vst2*`, `vst3*`, and `vst4*`; these cover normal stores, `_x2/_x3/_x4` multi-register stores, lane stores, scalar width families, polynomial types, `q` forms, and `mf8` special entries. The visible store instruction mnemonics are mainly `ST1`, `ST2`, `ST3`, and `ST4`, with A64-only fallbacks/special cases such as some `f64` structure stores using `ST1`.
- Subtract: `vsub_*`, scalar-shaped `vsubd_*` and `vsubh_f16`, high/narrow `vsubhn_high_*`, normal narrow `vsubhn_*`, and high widening `vsubl_high_*`, mapped to `SUB`, `FSUB`, `SUBHN`, `SUBHN2`, `SSUBL2`, and `USUBL2`.

## Control Flow

The chunk has no runtime control flow by itself. Its control-flow effect is through consumers that parse the JSON and generate or verify tests/signatures.

The visible consumer flow in `stdarch` is:

1. `crates/intrinsic-test/src/arm/json_parser.rs` deserializes the full JSON into `JsonIntrinsic` with `serde(deny_unknown_fields)`.
2. `get_neon_intrinsics` filters records to `SIMD_ISA == "Neon"` and converts each JSON record to an `Intrinsic<ArmIntrinsicType>`.
3. `json_to_intrinsic` parses `return_type.value` and each C-style argument, removes matching `Arguments_Preparation` metadata by argument name, converts immediate metadata into `Constraint::Equal` or `Constraint::Range`, and carries `Architectures` through as `arch_tags`.
4. `ci/intrinsic-test.sh` runs the `intrinsic-test` binary against `intrinsics_data/arm_intrinsics.json` for non-x86 targets.
5. `crates/stdarch-verify/tests/arm.rs` also includes this JSON and compares documented signatures against Rust intrinsic declarations.

The `instructions` field is deserialized but ignored by `intrinsic-test`'s `JsonIntrinsic` conversion in the visible parser. It is still part of the schema and remains relevant to documentation/verifier expectations.

## State And Data Effects

This chunk is immutable metadata. It does not read or write program state directly.

State affected indirectly:

- Signature verification depends on exact `name`, argument, return type, and architecture-tag data.
- Immediate constraints come from `Arguments_Preparation` ranges. Examples include shift counts such as `n` ranges based on element width, lane indices for `vst*_lane_*`, and SM3 `imm2` constrained to `0..=3`.
- Store entries model memory side effects through pointer arguments assigned to `Xn` and value operands assigned to `Vt`, `Vt2`, `Vt3`, or `Vt4`. The JSON itself does not encode aliasing, alignment, post-indexing, or memory-order behavior.
- High-half/narrowing forms model dependency on an existing low-half result operand `r`, usually in `Vd` lanes, while source vectors use `Vn`/`Vm`.
- Architecture tags gate which targets should expose or validate an intrinsic. A64-only records such as `vshrn_high_n_*`, SM3/SM4, many `f64` forms, and high widening/narrowing operations must not be treated as available on all Arm targets.

## Dependencies

- The full file must remain valid JSON array syntax; this line slice alone is structurally incomplete at both boundaries.
- `sources/rust/library/stdarch/vendor.yml` lists `intrinsics_data/arm_intrinsics.json` as vendored data.
- `sources/rust/library/stdarch/crates/intrinsic-test/src/arm/json_parser.rs` depends on exact field names including `SIMD_ISA`, `Arguments_Preparation`, `Architectures`, and `instructions`; unknown fields are rejected by serde.
- `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs` includes the same JSON for signature verification.
- `sources/rust/library/stdarch/ci/intrinsic-test.sh` invokes the intrinsic-test binary with this JSON for Arm-like targets.
- Type parsing depends on `ArmIntrinsicType::from_c`, so C type strings such as `poly128_t`, `mfloat8x8x4_t`, `float16x4_t`, and `uint64x2x4_t` must match the parser's known type vocabulary.
- Immediate range conversion depends on `Arguments_Preparation` using only `minimum` and `maximum` numeric keys for immediates.

## Risks And Invariants

- Boundary risk: line 294012 starts inside `vshlq_s64`, so chunk-local tooling cannot validate that object without previous lines. Line 310240 ends at the `name` of `vsubl_s16`, so that object's arguments, return type, registers, architectures, and instruction are in the next chunk.
- Schema rigidity is high. Because the parser uses `deny_unknown_fields`, spelling or casing changes to metadata keys can fail deserialization for the whole JSON file.
- Argument metadata must match parsed argument names. If an entry uses `val.val[0]` metadata for a structured value or `lane`/`n`/`imm2` metadata for immediates, consumers only apply constraints when names align with parsed arguments or expected nested metadata handling.
- Immediate ranges are semantic test constraints. Off-by-one errors in `n`, `lane`, or `imm2` bounds would generate incorrect accepted/rejected test cases.
- Architecture tags are part of the public availability contract. Marking an A64-only intrinsic as `v7`/`A32`, or dropping `A64` from a portable vector form, can create false positives or missing tests.
- Store-family records are highly repetitive and easy to corrupt by copy/paste. The number of `val.val[N]` operands, register lane suffixes, and instruction mnemonic must agree with the tuple arity, element width, and `q`/non-`q` form.
- Some apparent irregularities are intentional and should be checked against Arm documentation before editing, for example A64-only `f64` store forms, `vstrq_p128` using `STR`, and some `vst2_f64`/similar structure forms listing `ST1` rather than the family mnemonic.
- The `instructions` array is not used by the visible intrinsic-test conversion, so a mnemonic error may not be caught by that path even while signature tests pass.
- High-half forms (`*_high_*`, `*2` mnemonics) rely on the `r` operand preserving and combining with the lower half; replacing them with normal narrow/widen records would change semantics despite similar source types.

## Unresolved Cross-Chunk References

- The previous chunk contains the start of `vshlq_s64`, including its `SIMD_ISA`, `name`, `arguments`, `return_type`, and register metadata. This chunk only sees its architecture tail and `SSHL` instruction.
- The next chunk contains the rest of `vsubl_s16` and likely the remaining `vsubl_*`, `vsubq_*`, and subsequent Neon records.
- The authoritative origin of `arm_intrinsics.json` and any sync process from Arm's published intrinsic database are outside this slice; this chunk cannot determine whether a suspicious instruction mnemonic is generated or hand-maintained.
- Rust intrinsic implementations under `crates/core_arch` are outside this requested range, so this report cannot verify that every visible JSON `name` has a matching Rust API.
- Runtime generated tests and verifier skip lists are outside this chunk; entries that are intentionally missing tests or excluded from verification require cross-file confirmation.


### chunk_af5046abbd2e_0020 lines 310241-318945

# Chunk Research: chunk_af5046abbd2e_0020

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 310241-318945

## Scope

This chunk is the final slice of the generated Arm intrinsic metadata JSON. It starts inside the already-open `vsubl_s16` record, then covers complete Neon intrinsic records from `vsubl_s32` through `__jcvt`, and ends with the closing `]` for the top-level JSON array.

The data is declarative. Each record describes a SIMD intrinsic's public name, C-style argument list, return type, register/operand preparation, supported architecture tags, and one or more instruction mnemonics used to implement or model the intrinsic. The visible records are concentrated in the tail of the alphabetized Neon table: subtract/widen subtract, dot-product and matrix multiply-accumulate forms, table lookup/extension, transpose/interleave/deinterleave shuffles, bit-test compares, signed saturating add with unsigned operand, exclusive-or-and-rotate, zip operations, and the scalar JavaScript-conversion helper `__jcvt`.

## APIs And Data Defined

- `vsubl_*` and `vsubq_*` records describe widening subtract and 128-bit vector subtract intrinsics. Signed forms map to `SSUBL` or `SUB`, unsigned forms map to `USUBL` or `SUB`, and floating forms map to `FSUB`.
- `vsubw_*` and `vsubw_high_*` describe widening subtract from a wide accumulator, using `SSUBW`/`USUBW` for low halves and `SSUBW2`/`USUBW2` for high-half AArch64-only variants.
- `vsudot_*`, `vusdot_*`, and `vusmmlaq_s32` describe mixed signed/unsigned dot-product and matrix multiply-accumulate APIs. They take an accumulator `r`, byte-vector inputs, optional lane selectors, and return signed 32-bit accumulators. Instructions are `SUDOT`, `USDOT`, and `USMMLA`.
- `vtbl1_*` through `vtbl4_*` and `vtbx1_*` through `vtbx4_*` describe byte table lookup and table extension APIs for polynomial, signed, and unsigned 8-bit vector types. They use `TBL`, `TBX`, or synthesized multi-instruction forms such as `MOVI`, `CMHS`, `TBL`, `BIF`.
- `vtrn1*`, `vtrn2*`, `vtrn*`, and `vtrnq*` describe transpose/interleave operations over 8/16/32/64-bit lanes and float, polynomial, signed, and unsigned types. Single-result forms map to `TRN1` or `TRN2`; pair-return forms use both `TRN1` and `TRN2`.
- `vtst*`, `vtstd_*`, and `vtstq*` describe bitwise test intrinsics returning unsigned mask vectors or scalars. These map to `CMTST`, with some 64-bit vector/scalar variants marked A64-only and `vtst_p64`/`vtstq_p64` marked A32/A64.
- `vuqadd*` records describe signed saturating add with unsigned operand, mapping to `SUQADD`. They cover scalar byte/halfword/word/doubleword and 64-bit/128-bit vector forms, all A64-only in this chunk.
- `vuzp1*`, `vuzp2*`, `vuzp*`, and `vuzpq*` describe unzip/deinterleave operations. Single-result forms map to `UZP1` or `UZP2`; pair-return forms use both `UZP1` and `UZP2`.
- `vxarq_u64` describes the A64 `XAR` intrinsic over `uint64x2_t` with an immediate `imm6` constrained to 0-63.
- `vzip1*`, `vzip2*`, `vzip*`, and `vzipq*` describe zip/interleave operations. Single-result forms map to `ZIP1` or `ZIP2`; pair-return forms use both `ZIP1` and `ZIP2`.
- `__jcvt` is the final record. It takes `float64_t a`, returns `int32_t`, prepares `a` in `Dn`, is A64-only, and maps to `FJCVTZS`.

The schema fields visible in this chunk are consistent with earlier generated records: `SIMD_ISA`, `name`, `arguments`, `return_type.value`, `Arguments_Preparation`, `Architectures`, and `instructions`. `Arguments_Preparation` encodes both direct register classes such as `Vn.16B`, `Vm.4S`, `Vd.2S`, `Dn`, `Dd`, `Bd`, `Hd`, and synthetic operand construction such as `Zeros(64):a`, `a.val[1]:a.val[0]`, and `b.val[3]:b.val[2]`.

## Control Flow

There is no runtime control flow inside the JSON itself. Control flow appears when downstream generators or validation tools iterate the top-level array and emit Rust bindings, target-feature gates, intrinsic tests, or documentation from each record.

The effective consuming flow is:

1. Load the top-level JSON array of intrinsic records.
2. For each record, derive a public intrinsic declaration from `name`, `arguments`, and `return_type`.
3. Use `Arguments_Preparation` to map function parameters, immediate constraints, lane selectors, concatenated table operands, zero-extended operands, and accumulator/result registers onto the assembly or IR-level operand model.
4. Use `Architectures` to decide which Arm target variants expose the intrinsic.
5. Use `instructions` to associate the intrinsic with a single instruction or a required instruction sequence.

Pair-return APIs such as `vtrn_*`, `vuzp_*`, and `vzip_*` are represented as one API returning an `x2` aggregate type while listing two instructions in one instruction sequence. Accumulate APIs such as `vsudot_*`, `vusdot_*`, `vusmmlaq_s32`, and `vuqadd*` encode the accumulator/result argument in `Vd`/`Dd`/scalar destination registers, which downstream code must treat as tied state rather than as an independent read-only operand.

## State And Data Effects

- The chunk defines immutable metadata only; it performs no computation, mutation, I/O, or target probing.
- Generated consumers will treat records as authoritative state for which intrinsics exist, which argument and return types they use, which target architecture tags gate them, and which instruction names back them.
- Immediate and lane state is encoded explicitly for several APIs. `vsudot_*` and `vusdot_*` lane forms constrain `lane` to 0-1 for 8-byte lane sources and 0-3 for 16-byte lane sources. `vxarq_u64` constrains `imm6` to 0-63.
- Table lookup records depend on synthetic state construction. `vtbl1_*` zero-extends an 8-byte table into a 16-byte register, `vtbl3_*` and `vtbx3_*` zero-fill the fourth 8-byte slot, and `vtbl4_*`/`vtbx4_*` concatenate two 16-byte register groups.
- Architecture state varies by family. Many baseline Neon vector forms are tagged `v7`, `A32`, and `A64`; A64-only forms include `vsubq_f64`, high-half `vsubw_high_*`, `vuqadd*`, `vxarq_u64`, and `__jcvt`; dot-product and matrix-multiply records in this chunk are tagged `A32` and `A64` without `v7`.

## Dependencies

- The source depends on the JSON schema used by `stdarch` intrinsic-data tooling. The exact consumers are outside this chunk, but they must understand the field names, C-style type strings, register preparation mini-language, architecture tags, and instruction sequence layout.
- Type names such as `int8x8_t`, `uint8x16_t`, `poly8x8x4_t`, `float16x8_t`, and aggregate return types like `uint8x16x2_t` depend on the Arm Neon type model used elsewhere in the Rust `stdarch` generation pipeline.
- Instruction mnemonics depend on Arm architecture semantics: `SSUBL`, `USUBL`, `SUB`, `FSUB`, `SUDOT`, `USDOT`, `USMMLA`, `TBL`, `TBX`, `TRN1`, `TRN2`, `CMTST`, `SUQADD`, `UZP1`, `UZP2`, `XAR`, `ZIP1`, `ZIP2`, and `FJCVTZS`.
- Register-preparation strings depend on a parser or convention that can interpret lane widths/counts (`Vn.8B`, `Vm.2D`), scalar FP/SIMD registers (`Dn`, `Dm`, `Sd`, `Sn`, `Bd`, `Bn`, `Hd`, `Hn`), adjacent registers (`Vn+1.16B`), tuple fields (`a.val[1]:a.val[0]`), and synthetic zero-prefix notation (`Zeros(64):...`).
- The top-level JSON closing bracket is in this range, so whole-file JSON validity depends on all earlier chunks providing a valid array prefix and this chunk preserving the final record/comma/bracket structure.

## Risks And Invariants

- The requested line range starts mid-record. `vsubl_s16` begins before line 310241, so chunk-local parsing from the first requested line is not standalone JSON. Any worker or validator must include context before the chunk to parse that first visible object.
- The range ends at the file terminator. Adding a trailing comma after `__jcvt`, deleting the final `]`, or treating this as a partial snippet would break whole-file JSON parsing.
- `vtbx4_p8`, `vtbx4_s8`, and `vtbx4_u8` have arguments named `idx`, but `Arguments_Preparation` maps `"c"` to `Vm.8B` instead of mapping `"idx"`. This may be an intentional upstream data quirk or a schema bug, but it is visible in this chunk and is a high-risk mismatch for generators that require preparation keys to match argument names.
- Lane/immediate bounds are semantic API contracts. Widening a lane range, dropping `const int`, or losing the `imm6` 0-63 constraint could permit invalid codegen or miscompile tests.
- Architecture tags are not uniform across similar-looking families. For example, `vtst_s64`/`vtst_u64` are A64-only while `vtst_p64` is A32/A64, and dot-product records lack the `v7` tag despite being available to both A32 and A64 metadata. Consumers must not infer architecture support from name shape alone.
- Pair-return shuffle records list two instruction mnemonics in one sequence. A generator that assumes one instruction per intrinsic would mishandle `vtrn_*`, `vuzp_*`, and `vzip_*` aggregate-return APIs.
- Table lookup/extension records rely on operand concatenation and zero-padding strings. Treating those strings as plain argument names would lose the table layout needed to model `TBL`/`TBX` correctly.
- Accumulator/destination preparation for dot-product and saturating add forms uses destination registers for input `r`/`a`. Optimizers or codegen tests must preserve this tied operand behavior.

## Unresolved Cross-Chunk References

- The beginning of `vsubl_s16` is in the previous chunk; this chunk only sees its trailing arguments, return type, register preparation, architectures, and `SSUBL` instruction.
- Earlier chunks define the preceding entries in the same top-level array and establish whether adjacent intrinsic families have complete signed/unsigned/poly/float coverage.
- The actual Rust generator, schema validation rules, generated Rust source, tests, and feature-gating logic are outside this chunk. This report can infer expected consumers but cannot verify their implementation here.
- The meaning of architecture tags such as `v7`, `A32`, and `A64`, including finer feature gates for dot product, I8MM, SHA3/XAR, FP16, and JSCVT, must be resolved in generator code or adjacent metadata not visible in this range.
- The source of truth for whether the `vtbx4_*` `"c"` preparation key is accepted, ignored, or erroneous is outside this chunk.

