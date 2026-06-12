# Research: sources/nasm/travis/test/avx512f.asm

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a17a041f3762_0001: lines 1-1767
- chunk_a10018dcabcd_0002: lines 1768-3515
- chunk_95eafcda6b8f_0003: lines 3516-5263
- chunk_eec93d39320f_0004: lines 5264-7000

## Synthesized Findings

### chunk_a17a041f3762_0001 lines 1-1767

# Chunk Research: chunk_a17a041f3762_0001

Source path: `sources/nasm/travis/test/avx512f.asm`
Line range: 1-1767

## Scope

This chunk is the opening slice of NASM's generated AVX-512F encoding test file. Lines 1-9 identify the test as `avx512f`, declare the binary-output invocation (`-fbin -oavx512f.bin -O0 -DSRC`), and record that the cases were converted from the GNU binutils GAS Intel-syntax AVX-512F test by `gas2nasm.py`.

The executable assembly structure is minimal: lines 11-18 define a two-argument `testcase` macro, line 21 selects `bits 64`, and lines 23-1767 expand 1,745 `testcase` invocations. Each invocation pairs an expected byte sequence with one AVX-512F instruction spelling. The chunk covers arithmetic/addition, alignment, blend, broadcast, packed compare predicate families for `pd` and `ps`, and the beginning of scalar double compare predicate families. It ends in the middle of the `vcmple_oqsd` group.

## APIs And Data Defined

- Public macro API: `%macro testcase 2` accepts expected bytes as `%1` and source instruction text as `%2`.
- Conditional output modes:
  - When `BIN` is defined, `testcase` emits `db %1`, creating the reference byte stream directly from the listed hex bytes.
  - When `SRC` is defined, `testcase` emits `%2`, asking NASM to encode the instruction and allowing the harness to compare the assembled output against the reference bytes.
- Architecture mode: `bits 64` makes every following instruction test x86-64 encodings, including high register names such as `zmm30`, `zmm29`, `zmm28`, `xmm30`, `k5`, and `k7`.
- Test data shape: every testcase is a single macro call containing a brace-wrapped byte list and a brace-wrapped instruction. Visible encodings are EVEX-heavy and start mostly with `0x62`.

Visible mnemonic groups and line spans:

- `vaddpd`, `vaddps`, `vaddsd`, `vaddss`: lines 23-82.
- `valignd`: lines 83-97.
- `vblendmpd`, `vblendmps`: lines 98-125.
- `vbroadcastf32x4`, `vbroadcastf64x4`, `vbroadcasti32x4`, `vbroadcasti64x4`, `vbroadcastsd`, `vbroadcastss`: lines 126-177.
- Packed double compares: generic `vcmppd` and named predicates from `vcmpeqpd` through `vcmptrue_uspd`: lines 178-837.
- Packed single compares: generic `vcmpps` and named predicates from `vcmpeqps` through `vcmptrue_usps`: lines 838-1497.
- Scalar double compares: generic `vcmpsd` and named predicates from `vcmpeqsd` through the first four `vcmple_oqsd` cases: lines 1498-1767.

The cases exercise operand and encoding variants including unmasked and masked vector destinations, `{k7}` merge masks, `{k7}{z}` zeroing masks, `{rn-sae}`/`{ru-sae}`/`{rd-sae}`/`{rz-sae}` rounding controls, `{sae}` suppression, immediate predicates such as `0xab` and `0x7b`, memory operands, compressed displacement boundaries, and broadcast forms such as `{1to8}` and `{1to16}`.

## Control Flow

There is no branch-like runtime control flow. The only control logic is NASM preprocessor control inside `testcase`:

1. The test harness invokes NASM with either `-DBIN`, `-DSRC`, or another configured define set.
2. For each `testcase`, the preprocessor conditionally emits the expected bytes, the instruction source, or both if both symbols are defined.
3. NASM assembles the resulting stream in 64-bit mode.
4. The surrounding NASM test infrastructure compares outputs such as `stdout`, `stderr`, and `avx512f.bin` according to the `;Testname=` metadata.

Within the data sequence, control is linear and ordering matters only as a byte-for-byte expected-output sequence. The chunk starts at the file header and macro definition, so later chunks depend on this macro remaining in scope.

## State And Data Effects

- The chunk does not define labels, storage symbols, sections, relocations, external symbols, or callable routines.
- In `BIN` mode it contributes literal bytes to the output stream via `db`.
- In `SRC` mode it contributes assembled AVX-512F instructions whose machine bytes should match the corresponding literal byte lists.
- The implicit state is assembler mode and preprocessor state: `bits 64`, the presence of `BIN`/`SRC`, and the active `testcase` macro.
- Register and memory operands are test syntax, not runtime state setup. Memory references such as `[rcx]`, `[rax+r14*8+0x123]`, and `[rdx-0x2040]` are never executed here; they are only used to force specific ModRM/SIB/displacement encodings.
- Repeated compare predicate blocks intentionally duplicate some semantic aliases or named forms with the same immediate predicate byte, so duplicate-looking byte patterns are part of the corpus.

## Dependencies

- NASM preprocessor and assembler syntax: `%macro`, `%ifdef`, `%endif`, `db`, `bits 64`, EVEX register names, opmask syntax, rounding/SAE decorators, compressed broadcast memory decorators, and size names such as `ZWORD`, `YWORD`, `OWORD`, `QWORD`, and `DWORD`.
- The NASM test harness reads the leading `;Testname=avx512f` metadata and supplies command-line arguments/defines. The visible metadata says this test is assembled as a flat binary with `-O0 -DSRC`.
- The expected byte sequences come from a converted GAS testcase. Correctness depends on the converter preserving byte order, operand order, immediate values, decorator syntax, and memory-size annotations.
- The chunk is part of a 7,000-line source file. Later chunks reuse the macro and mode established here; this first chunk is not an independent whole-file test unless assembled with only lines 1-1767.
- Instruction acceptance and encoding depend on NASM's AVX-512F instruction tables outside this file. This file is a consumer/regression test for those tables, not the implementation.

## Risks And Invariants

- The central invariant is one-to-one agreement between each instruction spelling and its expected byte list. A change to either side can invalidate the regression test even if the assembly still parses.
- `testcase` must preserve its conditional dual-output behavior. Changing `BIN`/`SRC` handling would affect the entire file, not only this chunk.
- `bits 64` is required for these operand forms and high-register encodings. Removing or moving it would change parse/encoding behavior for all following cases.
- Memory displacement cases intentionally test compressed displacement thresholds, for example `ZWORD [rdx+0x1fc0]` versus `ZWORD [rdx+0x2000]`, `QWORD [rdx+0x3f8]` versus `QWORD [rdx+0x400]`, and negative boundary pairs. These are easy to break with formatting or size-annotation edits.
- Decorator placement is part of the parser surface: `{k7}`, `{z}`, `{sae}`, rounding controls, and broadcast decorators must stay attached to the correct operands.
- Many compare predicate groups appear in repeated 14-, 16-, or 28-case patterns. The repetition is intentional and should not be deduplicated mechanically; it tests aliases and immediate predicate encodings.
- The chunk boundary at line 1767 cuts through the `vcmple_oqsd` group, so validating group completeness inside this chunk alone would produce a false failure.
- Because source comments say the file was converted from GAS, manual edits risk diverging from the upstream test corpus and from `gas2nasm.py`'s generated style.

## Unresolved Cross-Chunk References

- Lines after 1767 continue the `vcmple_oqsd` cases that started at line 1764; line 1768 begins the remaining displacement-boundary cases for that predicate.
- The rest of the scalar double predicate family, scalar single compare tests, and later AVX-512F instruction groups are outside this chunk.
- The file-level end state, including whether any macros are undefined or whether additional modes/sections appear later, cannot be confirmed from this slice.
- The generated `avx512f.bin` comparison behavior is controlled by the broader NASM travis/test harness, which is outside this source chunk.
- The implementation under test, NASM's AVX-512F parser/encoder tables, is outside this file; this chunk only exposes the regression expectations those components must satisfy.


### chunk_a10018dcabcd_0002 lines 1768-3515

# Chunk Research: chunk_a10018dcabcd_0002

Source path: `sources/nasm/travis/test/avx512f.asm`
Line range: 1768-3515

## Scope

This chunk is a contiguous slice of NASM's AVX-512F assembler regression fixture. The file is sourced from the binutils GAS AVX-512F Intel-syntax testcase and converted for NASM. The visible range is entirely `testcase` macro invocations: each row pairs an expected machine-code byte sequence with one AVX-512F assembly instruction spelling.

The range begins near the end of scalar double-precision compare predicate coverage, continues through scalar single-precision compare predicates, compare/unordered instructions, compression/expansion, conversions, divide instructions, extract instructions, and a large group of FMA/FMSUB/FNMADD/FNMSUB instruction forms. It ends mid-family at `vfnmsub132ps`; the remainder of that mnemonic group continues in the next chunk.

## APIs And Data Defined

- The chunk does not define new macros, labels, functions, sections, or externally visible symbols.
- The active API surface is the file-level `testcase` macro defined earlier in the file. In `BIN` mode it emits the first argument with `db`; in `SRC` mode it assembles the second argument as source. Every line in this chunk is data consumed by that macro.
- Each testcase has the shape `testcase { bytes }, { instruction }`. The bytes are the expected EVEX/VEX-style encoding, and the instruction is the NASM syntax that must assemble to those bytes.
- The chunk uses 64-bit mode inherited from the file prologue, so addressing forms and register names are interpreted as x86-64.

Visible instruction families include:

- Scalar double compare suffixes from `vcmple_oqsd` through `vcmptrue_ussd` at lines 1768-1875.
- Scalar single compare forms from generic immediate `vcmpss` through named predicates such as `vcmpeqss`, `vcmpltss`, `vcmpunordss`, `vcmpfalsess`, `vcmptruess`, and their ordered/unordered quiet/signaling aliases at lines 1876-2253.
- `vcomisd` and `vcomiss` register, SAE, and memory operand encodings at lines 2254-2269.
- `vcompresspd` and `vcompressps` store and register forms, including writemask and zeroing forms at lines 2270-2289.
- Conversion instructions at lines 2290-2628, including `vcvtdq2pd`, `vcvtdq2ps`, `vcvtpd2dq`, `vcvtpd2ps`, `vcvtpd2udq`, `vcvtph2ps`, `vcvtps2dq`, `vcvtps2pd`, `vcvtps2ph`, `vcvtps2udq`, `vcvtsd2si`, `vcvtsd2ss`, `vcvtsi2sd`, `vcvtsi2ss`, `vcvtss2sd`, `vcvtss2si`, truncating forms, and unsigned conversion forms.
- Floating divide instructions `vdivpd`, `vdivps`, `vdivsd`, and `vdivss` at lines 2629-2688.
- Expand/extract operations `vexpandpd`, `vexpandps`, `vextractf32x4`, `vextractf64x4`, `vextracti32x4`, `vextracti64x4`, and `vextractps` at lines 2689-2731.
- Fused multiply-add/subtract families at lines 2732-3515, covering `vfmadd132/213/231*`, `vfmaddsub132/213/231*`, `vfmsub132/213/231*`, `vfmsubadd132/213/231*`, `vfnmadd132/213/231*`, and the beginning of `vfnmsub132*`.

Operand and encoding patterns covered in this chunk include:

- High-numbered vector registers such as `xmm29`, `xmm30`, `ymm29`, `ymm30`, `zmm29`, and `zmm30`, stressing EVEX high-register extension bits.
- Opmask operands `{k7}`, destination writemasks such as `k5{k7}`, and zeroing forms `{z}`.
- SAE and rounding controls: `{sae}`, `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, and `{rz-sae}`.
- Broadcast memory operands such as `DWORD [rcx]{1to16}`, `QWORD [rcx]{1to8}`, and related displaced forms.
- Memory addressing forms using `[rcx]`, `[rax+r14*8+0x123]`, positive short displacements, positive 32-bit displacements, negative short displacements, and negative 32-bit displacements.
- Immediate operands for compare predicates, extract lanes, and `vcvtps2ph`, including representative values `0xab` and `0x7b`.

## Control Flow

There is no runtime branching or procedural control flow inside this chunk. Assembly output is driven by NASM preprocessing:

1. The harness assembles the file with either `-DSRC`, `-DBIN`, or both depending on the test mode.
2. For each `testcase`, the macro either emits the literal expected bytes with `db` or asks NASM to assemble the instruction operand.
3. The test harness compares the output bytes or validates that NASM accepts and encodes the source spelling as expected.

The effective flow is linear and order-preserving. Later testcases do not depend on earlier testcases for labels or state; the only shared state is the global 64-bit mode and the macro definition established before this chunk.

## State And Data Effects

- In `BIN` mode, each testcase appends bytes to the output binary. This chunk contributes a long contiguous byte stream for the visible AVX-512F instruction encodings.
- In `SRC` mode, each testcase contributes an actual instruction to the assembled output. There are no labels, relocations, or data references that introduce link-time state.
- The chunk does not mutate assembler variables, define symbols, switch sections, or alter mode.
- The test data is intentionally repetitive. Repeated blocks exercise the same mnemonic across register, memory, masked, zeroing, SAE/rounding, broadcast, immediate, and displacement-size variants.
- Displacement boundary cases are a significant part of the data: examples such as `+0x1fc` versus `+0x200`, `+0x3f8` versus `+0x400`, `+0x1fc0` versus `+0x2000`, and their negative counterparts test compressed displacement scaling and promotion to full displacement encodings.

## Dependencies

- The file-level `testcase` macro and `bits 64` directive are defined before this range and are required for all lines here.
- NASM's parser and encoder for AVX-512F Intel syntax must understand EVEX prefix construction, high vector registers, opmask syntax, zeroing, rounding/SAE modifiers, memory broadcasts, scaled-index addressing, and compressed displacement rules.
- The test originates from binutils GAS coverage, so the expected byte sequences depend on parity with the upstream GAS testcase as converted by `gas2nasm.py`.
- The surrounding NASM test harness reads the `;Testname=avx512f; Arguments=-fbin -oavx512f.bin -O0 -DSRC; Files=stdout stderr avx512f.bin` metadata near the top of the file.
- The expected encodings are meaningful only in the context of the x86-64 backend and the AVX-512F instruction table definitions elsewhere in NASM.

## Risks And Invariants

- Byte/instruction pairs must remain exactly aligned. A single changed byte, register number, mask, rounding modifier, immediate, memory size, or displacement can make the regression test either fail incorrectly or stop covering the intended encoder path.
- The fixture depends on exact compressed-displacement behavior. The paired boundary forms around powers of two are easy to mis-edit because the source displacements are scaled by operand width or broadcast element size.
- Several named compare predicates map to immediate predicate bytes. Accidental aliasing or suffix changes can still assemble but verify the wrong predicate encoding.
- Register choices are deliberate. High registers such as `zmm30` and index register `r14` test EVEX prefix extension bits, not just ordinary operand selection.
- Mask and zeroing forms must be preserved separately. For instructions such as `vcompress*`, `vexpand*`, conversion, divide, and FMA families, `{k7}` and `{k7}{z}` encode different EVEX bits and have different acceptance rules.
- The chunk is not standalone assembly. It relies on macro definitions and mode from earlier lines and ends before completing the `vfnmsub132ps` memory-displacement variants.
- Because this file is generated or converted from another assembler's test, hand edits risk drifting from the upstream source unless regenerated consistently.

## Unresolved Cross-Chunk References

- Lines before 1768 contain the macro definition, file metadata, 64-bit mode selection, earlier AVX-512F arithmetic and compare coverage, and the beginning of the scalar double compare family that this chunk continues.
- Lines after 3515 contain the remainder of `vfnmsub132ps` beginning with displaced memory operands at line 3516, then additional `vfnmsub*` and later AVX-512F instruction families.
- The final per-file report must merge this chunk with neighboring chunks to describe the complete `avx512f.asm` fixture and its total instruction-family coverage.
- The actual encoder implementation, opcode tables, and Travis/NASM test runner logic are outside this source chunk; this range only supplies input and expected byte data for those components.


### chunk_95eafcda6b8f_0003 lines 3516-5263

# Chunk Research: chunk_95eafcda6b8f_0003

Source path: `sources/nasm/travis/test/avx512f.asm`
Line range: 3516-5263

## Scope

This chunk is a middle slice of NASM's AVX-512F assembler test input. It contains 1,748 `testcase` macro invocations and no macro definitions, labels, directives, procedures, or standalone executable control structure. Each row pairs an expected byte sequence with the AVX-512 Intel-syntax instruction that should assemble to those bytes.

The range begins in the middle of the `vfnmsub132ps` cases, after the register and earlier memory forms that are visible in the previous chunk. It ends in the middle of the `vpsllvd` cases, before the remaining displacement and broadcast forms and before later shift families.

## APIs And Data Defined

- The only visible API use is the two-argument `testcase` macro defined earlier in the file. In `BIN` mode its first argument emits raw expected bytes with `db`; in `SRC` mode its second argument emits the assembly instruction.
- The chunk defines test data, not reusable symbols. It contributes expected encodings for EVEX AVX-512F instruction forms.
- Floating-point arithmetic and scalar/vector forms covered here include `vfnmsub132*`, `vfnmsub213*`, `vfnmsub231*`, `vgetexp*`, `vgetmant*`, `vmax*`, `vmin*`, `vmul*`, and move instructions such as `vmovapd`, `vmovaps`, `vmovd`, `vmovq`, `vmovsd`, and `vmovss`.
- Integer/vector families covered here include `vpabs*`, `vpadd*`, `vpand*`, `vpblendm*`, `vpbroadcast*`, `vpcmp*`, `vpcmpeq*`, `vpcmpgt*`, `vpcompressd`, `vpermd`, `vpermil*`, `vpermpd`, `vpermps`, `vpermq`, `vpexpand*`, `vpmax*`, `vpmin*`, `vpmovsx*`, `vpmovzx*`, `vpmuldq`, `vpmulld`, `vpmuludq`, `vpord`, `vporq`, `vpshufd`, `vpslld`, `vpsllq`, and the start of `vpsllvd`.
- Gather/scatter coverage appears for `vgatherdpd`, `vgatherdps`, `vgatherqpd`, `vpgatherdd`, `vpgatherdq`, `vpgatherqq`, `vpscatterdd`, `vpscatterdq`, and `vpscatterqq`.
- Operand patterns intentionally stress high registers and EVEX features: `zmm30`, `zmm29`, `zmm28`, `ymm31`, `zmm31`, mask registers `{k7}` and `{k1}`, zeroing `{z}`, SAE/rounding suffixes, immediate bytes such as `0xab` and `0x7b`, scalar memory, broadcast memory, gather/scatter index addressing, and compressed displacement boundaries.

## Control Flow

There is no local branch or call control flow. Test execution is controlled by the macro and by NASM command-line defines:

1. The file is assembled as 64-bit code.
2. For each line, `testcase` either emits the expected byte list or emits the instruction under test.
3. The test harness compares the assembled instruction stream against the expected byte stream for the same rows.

The chunk's ordering is data-order control for the test stream. If a row is inserted, removed, or reordered only on one side of the expected/source generation mode, later byte comparisons can become misleading even if individual instructions are valid.

## State And Data Effects

- The chunk has no runtime mutable state. Register names and memory operands are assembly operands used to test encoders, not executed by this file as a program.
- In `BIN` mode, each row appends literal bytes to the output binary. The byte arrays are the expected EVEX prefix, opcode, ModRM/SIB, displacement, and immediate encodings.
- In `SRC` mode, each row appends the machine code produced by NASM for the listed instruction.
- Address operands are synthetic and chosen to exercise encoding state: base-only `[rcx]`, SIB forms such as `[rax+r14*8+0x123]`, compressed disp8 boundary forms around positive and negative limits, broadcast qualifiers such as `{1to8}` and `{1to16}`, and gather/scatter forms using vector index registers.
- Masking state is encoded in EVEX `aaa` bits, zeroing in EVEX `z`, vector length in EVEX `L'L`, broadcast/rounding/SAE in EVEX `b` and related fields, and high-register selection through EVEX inverted register fields.

## Dependencies

- The `testcase` macro and `bits 64` directive are defined before this chunk in `sources/nasm/travis/test/avx512f.asm`.
- The file header states that these AVX-512F cases were converted from GNU binutils gas tests using `sources/nasm/test/gas2nasm.py`.
- The test is consumed by NASM's test harness under `sources/nasm/travis`, including scripts such as `travis/nasm-t.py` and build metadata that assemble the file with `-fbin`, `-O0`, and either source or expected-byte mode.
- Correct behavior depends on NASM's parser accepting Intel AVX-512 syntax, decorators, memory-size keywords (`ZWORD`, `YWORD`, `OWORD`, `QWORD`, `DWORD`), and gather/scatter addressing syntax.
- Correct comparison depends on NASM's EVEX encoder, ModRM/SIB displacement selection, compressed displacement scaling, immediate encoding, and high-register encoding rules.

## Risks And Invariants

- The byte list must exactly match the instruction operand form on the same row. A single prefix byte change can alter mask, zeroing, broadcast, SAE, vector length, opcode map, or register-extension semantics.
- Many rows intentionally sit on compressed-displacement boundaries: for full 512-bit memory forms, examples include `+0x1fc0`, `+0x2000`, `-0x2000`, and `-0x2040`; for broadcast/scalar forms, examples include `+0x3f8/+0x400`, `+0x1fc/+0x200`, and the matching negative limits. These are high-risk because the assembler must switch between disp8*N and full disp32 at the right point.
- Duplicate-looking gather/scatter rows are visible, for example repeated `[r14+...+0x7b]` cases. They may be intentional carryovers from the upstream gas test and should not be removed as accidental duplicates without checking the original generator and expected test semantics.
- Scalar instructions with `{sae}` or explicit rounding are sensitive to legal decorator combinations. Applying vector-style decorators to scalar-only forms, or vice versa, would change parser coverage and may hide regressions.
- The file uses high numbered registers (`zmm30`, `zmm31`, `r14`, `r9`) to force EVEX and REX/X/B extension coverage. Simplifying operands to low registers would weaken the test.
- The chunk starts and ends mid-family, so local instruction-family counts are not complete coverage counts for `vfnmsub132ps` or `vpsllvd`.

## Unresolved Cross-Chunk References

- Lines before 3516 contain the file header, macro definition, `bits 64`, and earlier AVX-512F test families. The beginning of the `vfnmsub132pd` and `vfnmsub132ps` family is outside this chunk.
- Lines after 5263 complete the `vpsllvd` memory/broadcast forms and continue into later shift and AVX-512F instruction families.
- The exact harness comparison behavior is outside this chunk; this range only shows the testcase rows consumed by that harness.
- The upstream binutils source test and the conversion script determine why some rows are duplicated or ordered as shown. That provenance is referenced in the file header but not visible inside this chunk.


### chunk_eec93d39320f_0004 lines 5264-7000

# Chunk Research: chunk_eec93d39320f_0004

Source path: `sources/nasm/travis/test/avx512f.asm`
Line range: 5264-7000

## Scope

This chunk is the final 1,737-line slice of the NASM AVX-512F assembly test file. It is a flat table of `testcase` macro invocations, each pairing an expected byte sequence with an Intel-syntax instruction form. The source file is 7,000 lines long, so this range reaches end of file.

The chunk begins in the middle of the `vpsllvd` test group and then covers many AVX-512F vector, scalar, mask-register, conversion, permutation, shuffle, move, extract, scatter, rounding, rotate, and narrow/store encodings. The file-level `testcase` macro and `bits 64` mode are defined before this range.

## APIs And Data Defined

- No functions, labels, exported symbols, sections, or runtime data objects are defined in this chunk.
- The only API-like surface is the repeated macro call shape: `testcase { expected bytes }, { instruction }`.
- When `BIN` is defined, the macro expands the first argument as `db` byte data. When `SRC` is defined, it emits the second argument as real NASM assembly. This chunk therefore supplies both expected binary encodings and source forms for assembler regression testing.
- The visible instruction operands heavily exercise high register numbers and EVEX fields: `zmm30`, `zmm29`, `zmm28`, `zmm31`, `xmm30`, `xmm29`, `k1`, `k5`, `k6`, `k7`, `r8`, `r13`, `r13d`, `r14`, `eax`, `ebp`, `rax`, `rcx`, `rdx`, and `r9`.
- Memory operands cover plain vector memory sizes such as `ZWORD`, `OWORD`, `QWORD`, `DWORD`, and `WORD`; compressed displacement boundaries such as `+0x1fc`, `+0x200`, `-0x200`, `-0x204`, `+0x3f8`, `+0x400`, `-0x400`, `-0x408`, `+0x7f0`, `+0x800`, `-0x800`, `-0x810`, `+0x1fc0`, `+0x2000`, `-0x2000`, and `-0x2040`; SIB forms like `[rax+r14*8+0x123]`; and VSIB scatter forms like `[r14+ymm31*8+0x7b]{k1}` and `[r9+zmm31*1+0x100]{k1}`.
- EVEX features under test include writemasks, zeroing masks, scalar and vector static rounding or SAE modifiers, broadcast forms such as `{1to16}` and `{1to8}`, immediate bytes including `0xab` and `0x7b`, compressed displacement selection, and opmask-register instructions.

Major visible instruction families include:

- Shift and rotate: `vpsllvd`, `vpsllvq`, `vpslld`, `vpsllq`, `vpsrad`, `vpsraq`, `vpsravd`, `vpsravq`, `vpsrld`, `vpsrlq`, `vpsrlvd`, `vpsrlvq`, `vprolvd`, `vprolvq`, `vprold`, `vprolq`, `vprorvd`, `vprorvq`, `vprord`, and `vprorq`.
- Integer logic, arithmetic, test, unpack, and ternary logic: `vpsubd`, `vpsubq`, `vptestmd`, `vptestmq`, `vpunpckhdq`, `vpunpckhqdq`, `vpunpckldq`, `vpunpcklqdq`, `vpxord`, `vpxorq`, `vpternlogd`, and `vpternlogq`.
- Floating point arithmetic, approximations, square roots, comparisons, and unpack/shuffle: `vsubpd`, `vsubps`, `vsubsd`, `vsubss`, `vrcp14*`, `vrsqrt14*`, `vsqrt*`, `vucomisd`, `vucomiss`, `vunpckh*`, `vunpckl*`, `vshufpd`, and `vshufps`.
- Permute, align, and cross-lane shuffle: `vpermq`, `vpermpd`, `vpermt2d`, `vpermt2q`, `vpermt2ps`, `vpermt2pd`, `vpermi2d`, `vpermi2q`, `vpermi2ps`, `vpermi2pd`, `valignq`, `vshuff32x4`, `vshuff64x2`, `vshufi32x4`, and `vshufi64x2`.
- Conversions and narrowing stores: unsigned scalar conversions `vcvtsd2usi`, `vcvtss2usi`, `vcvttsd2usi`, `vcvttss2usi`, `vcvtusi2sd`, `vcvtusi2ss`; packed unsigned conversion tests `vcvttpd2udq`, `vcvttps2udq`; half conversion `vcvtps2ph`; and `vpmov*`, `vpmovs*`, `vpmovus*` narrowing variants.
- Memory movement, compression, extract, scatter, and opmask operations: `vmovapd`, `vmovaps`, `vmovdqa32`, `vmovdqa64`, `vmovdqu32`, `vmovdqu64`, `vmovupd`, `vmovups`, `vpcompressq`, `vextractf32x4`, `vextractf64x4`, `vextracti32x4`, `vextracti64x4`, `vscatterdpd`, `vscatterdps`, `vscatterqpd`, `kandw`, `kandnw`, `korw`, `kxnorw`, `kxorw`, `knotw`, `kortestw`, `kshiftrw`, `kshiftlw`, `kmovw`, and `kunpckbw`.

## Control Flow

There is no runtime control flow in this chunk. The assembler processes each `testcase` invocation sequentially.

The test flow is controlled by the macro defined before the chunk:

1. The NASM test harness assembles this file in 64-bit mode.
2. For `SRC` mode, each `testcase` expands to the instruction in the second argument, causing NASM to encode the instruction.
3. For `BIN` mode, each `testcase` expands to `db` bytes from the first argument, creating the reference byte stream.
4. The harness can compare the generated binary stream against the byte stream encoded in the table.

Within this range, control does not branch or depend on labels. Ordering still matters for binary comparison because every generated byte sequence is concatenated in source order.

## State And Data Effects

- The chunk has no runtime state, no variables, and no data mutation beyond assembly-time output generation.
- Assembly state depends on earlier file context: `bits 64` is active, and the `testcase` macro definition is already in scope.
- The generated binary state is the concatenation of all expected instruction encodings or all assembled instruction encodings, depending on the preprocessor symbol used.
- The test cases intentionally vary EVEX prefix state encoded in bytes: opmask selection, zeroing/merging, vector length, operand-size interpretation, high-register extension bits, broadcast flags, static rounding/SAE bits, immediate fields, VSIB index fields, and compressed displacement scaling.
- Several repeated-looking rows are deliberate regression cases. For example, scatter groups duplicate the first encoding/source pair before testing alternate base/index/scale/displacement forms.

## Dependencies

- The local `testcase` macro from lines 11-18 is required. Without it, every line in this chunk is an undefined macro invocation.
- The `bits 64` directive from line 21 is required for the register names and addressing forms used here.
- The file-level test metadata names the test as `avx512f` and uses NASM command-line flags including `-fbin`, `-O0`, and `-DSRC`.
- NASM must understand AVX-512F Intel syntax, EVEX encodings, opmask registers, high vector registers, broadcast suffixes, SAE/rounding decorators, VSIB addressing, and compressed displacement rules.
- The test provenance comments before this chunk say the cases were converted from the GNU binutils GAS AVX-512F Intel-syntax test. The byte sequences in this table implicitly depend on that upstream expected encoding set and the converter preserving equivalent NASM syntax.
- External test scripts or harness files are responsible for assembling the source and comparing `avx512f.bin`; this chunk only provides table entries.

## Risks And Invariants

- Exact byte fidelity is the primary invariant. A single byte change can make the regression test accept a wrong encoding or reject a correct one.
- Source operands and expected byte arrays must stay paired line by line. The table is too large for manual editing to be safe without reassembly and binary comparison.
- Compressed displacement boundary rows are high risk because small numeric changes can switch between disp8*N and full disp32 encodings.
- EVEX prefix bytes encode several independent fields at once. Edits to masks, zeroing, high registers, broadcasts, rounding, or vector width can require non-obvious prefix-byte updates.
- Scalar conversion groups are sensitive to destination register width and signedness spelling: `eax`, `r13d`, `rax`, and `r8` select different encodings from otherwise similar operands.
- Opmask `kmovw` tests mix register-register, register-memory, memory-register, GPR-to-mask, and mask-to-GPR forms; these use VEX encodings rather than the EVEX `0x62` prefix used by most of the chunk.
- The `vpmov*` narrowing groups appear in two clusters. Earlier lines 5893-5922 include minimal register forms for several mnemonics, while lines 6731-6835 expand memory and mask variants; treating one cluster as a duplicate of the other would lose coverage.
- The source range begins mid-instruction-family, so chunk-local analysis of `vpsllvd` is incomplete unless the preceding range is considered.
- This final chunk ends exactly at EOF after the `vpermi2pd` group. There is no visible file terminator directive or section boundary after line 7000.

## Unresolved Cross-Chunk References

- The macro definition, file metadata, `bits 64`, and the start of the `vpsllvd` group are outside this chunk in earlier lines.
- The prior chunk contains the beginning of the shift/logic test progression and is needed to understand whether line 5264 completes a larger standard pattern for `vpsllvd`.
- The generated or converted source used to create the test table is not present here, so the authoritative reason for each case selection and duplicate scatter row remains external.
- The NASM test harness that interprets the `Testname` comment, chooses `SRC` or `BIN`, invokes NASM, and compares the binary output is outside this file.
- No later chunk exists for this file: line 7000 is EOF, so unresolved references after this point are harness-level rather than source-continuation references.

