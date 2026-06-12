# Research: sources/nasm/test/avx512f.asm

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4b44caa99540_0001: lines 1-1767
- chunk_c50ca4a13a8d_0002: lines 1768-3515
- chunk_f5a111b7c643_0003: lines 3516-5263
- chunk_e06e2ac0cae1_0004: lines 5264-7000

## Synthesized Findings

### chunk_4b44caa99540_0001 lines 1-1767

# Chunk Research: chunk_4b44caa99540_0001

Source path: `sources/nasm/test/avx512f.asm`
Line range: 1-1767

## Scope

This chunk is the opening 1,767 lines of a 7,000-line NASM AVX-512F encoding test. It contains the test metadata, the local `testcase` macro, `bits 64`, and the first 1,745 `testcase` invocations. The body is generated-style data: each testcase pairs an expected byte sequence with one Intel-syntax NASM instruction form.

The file header says the testcases were taken from the GNU binutils GAS AVX-512F Intel-syntax test and converted for the NASM test suite with `gas2nasm.py`.

## APIs And Interfaces

- `;Testname=avx512f; Arguments=-fbin -oavx512f.bin -O0 -DSRC; Files=stdout stderr avx512f.bin` is NASM test-suite metadata. It identifies the test name, assembler arguments, and expected artifacts.
- `%macro testcase 2` is the only local API in this chunk. It accepts two arguments:
  - `%1`: a brace-wrapped byte list, emitted as `db %1` only when `BIN` is defined.
  - `%2`: a brace-wrapped source instruction, assembled only when `SRC` is defined.
- `bits 64` fixes all subsequent instruction encoding to 64-bit mode.
- The consumer-facing surface is therefore the macro call format:
  - `testcase { expected bytes }, { instruction }`
  - Under `-DSRC`, the NASM instruction stream is assembled.
  - Under `-DBIN`, the golden bytes are emitted directly.

## Instruction Coverage In This Chunk

The chunk begins with vector add and alignment/blend/broadcast forms, then spends most of the range on floating-point compare encodings.

Covered families include:

- Add: `vaddpd`, `vaddps`, `vaddsd`, `vaddss`.
- Alignment/blend: `valignd`, `vblendmpd`, `vblendmps`.
- Broadcast: `vbroadcastf32x4`, `vbroadcastf64x4`, `vbroadcasti32x4`, `vbroadcasti64x4`, `vbroadcastsd`, `vbroadcastss`.
- Packed compare double/single: generic immediate forms `vcmppd`, `vcmpps`, plus aliases such as `vcmpeq*`, `vcmplt*`, `vcmple*`, `vcmpunord*`, `vcmpneq*`, `vcmpnlt*`, `vcmpnle*`, `vcmpord*`, `vcmpnge*`, `vcmpngt*`, `vcmpfalse*`, `vcmpge*`, `vcmpgt*`, and `vcmptrue*`.
- Scalar double compare: `vcmpsd` and aliases through the start of `vcmple_oqsd`.

The packed compare aliases are represented for both `pd` and `ps` element types, including ordered/unordered and signaling/quiet predicate suffix variants such as `_oq`, `_os`, `_uq`, `_us`, `_spd`, and `_sps`.

## Control Flow

There is no runtime branch or executable control-flow graph in the usual program sense. Assembly-time control flow is entirely preprocessor-driven:

1. NASM reads the test-suite metadata comments.
2. NASM defines `testcase`.
3. `bits 64` selects x86-64 encoding mode.
4. Each `testcase` invocation expands independently.
5. If `BIN` is defined, macro expansion emits the expected bytes via `db`.
6. If `SRC` is defined, macro expansion emits the instruction operand text.

The test harness can compare assembly output generated from `SRC` against direct byte output generated from `BIN`. This chunk itself does not define labels, jumps, symbols, or data dependencies between testcases.

## State And Data

State is limited to assembler/preprocessor state:

- Macro state: `testcase` remains defined after line 18 and is used by all cases in this chunk.
- Mode state: `bits 64` affects every testcase from line 23 onward.
- Conditional state: `BIN` and `SRC` decide whether bytes, source, or both are emitted.

The testcase data exercises:

- EVEX high registers: mostly `zmm30`, `zmm29`, `zmm28`, `xmm30`, `xmm29`, `xmm28`, mask registers `k5` and `k7`.
- Writemask and zeroing forms: e.g. `{k7}` and `{k7}{z}`.
- Rounding and exception suppression forms: `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`, and `{sae}`.
- Full vector memory operands: `ZWORD`, `YWORD`, `OWORD`, `QWORD`, and `DWORD`.
- EVEX broadcast memory operands: `{1to8}` and `{1to16}`.
- Addressing modes: `[rcx]`, `[rax+r14*8+0x123]`, and compressed-displacement boundary cases around `[rdx+...]` and `[rdx-...]`.

The displacement cases are deliberate boundary tests for EVEX compressed displacement versus full displacement encodings. Examples in this chunk include:

- 64-byte vector displacements: `+0x1fc0`, `+0x2000`, `-0x2000`, `-0x2040`.
- 8-byte broadcast/scalar displacements: `+0x3f8`, `+0x400`, `-0x400`, `-0x408`.
- 4-byte broadcast/scalar displacements: `+0x1fc`, `+0x200`, `-0x200`, `-0x204`.
- 16-byte and 32-byte broadcast source displacements: `+0x7f0`/`+0x800` and `+0xfe0`/`+0x1000`, with matching negative limits.

## Dependencies

- NASM syntax and preprocessor semantics are required for `%macro`, `%ifdef`, `db`, and the AVX-512 operand syntax.
- The test depends on NASM's AVX-512F encoder recognizing Intel-syntax instructions, EVEX prefixes, mask registers, SAE/rounding modifiers, memory broadcast modifiers, and size keywords such as `ZWORD`.
- The expected byte sequences depend on the external source test from GNU binutils GAS, as noted in the file header, but no external file is included at assembly time.
- The surrounding NASM test harness interprets the `;Testname=...` metadata and likely runs the source and binary variants for comparison.

## Risks And Edge Cases

- The same mnemonic/predicate forms are intentionally repeated in contiguous blocks. For example, packed compare aliases such as `vcmpeqpd`, `vcmpltpd`, and related forms appear in duplicated groups with identical bytes. This may be testing alias handling or may reflect generated duplication from the source conversion; a maintainer should avoid deduplicating without understanding the harness expectations.
- The macro can emit both bytes and instructions if both `BIN` and `SRC` are defined. The listed metadata uses `-DSRC`; binary golden generation presumably happens in a separate harness mode.
- The range contains many compressed displacement boundary cases. Off-by-one changes in displacement scaling, memory-size inference, or broadcast element size would silently alter the expected EVEX encoding.
- Scalar compare forms in this chunk require a writemask on many aliases, e.g. `k5{k7}` with `xmm29,xmm28` or memory operands. Their semantics differ from packed forms even though the same opcode family is used.
- The source uses high-numbered vector registers and extended addressing through `r14`, which specifically exercises EVEX prefix extension bits. Simplifying registers would reduce coverage.
- Because this is generated-style assembly, formatting and operand spelling are part of the test surface. Changes to case, size keywords, suffix aliases, or modifier placement can affect parser coverage even when the instruction semantics look equivalent.

## Unresolved Cross-Chunk References

- This line range ends in the middle of the scalar-double compare alias matrix. Line 1767 covers `vcmple_oqsd k5{k7},xmm29,QWORD [rax+r14*8+0x123]`; subsequent same-family forms beginning at line 1768 continue the remaining displacement cases for `vcmple_oqsd` and then proceed into later scalar compare predicates.
- The macro definition and `bits 64` mode established here remain active for all later chunks of `sources/nasm/test/avx512f.asm`.
- Later chunks are needed to complete the full AVX-512F instruction coverage and to see whether the file introduces any additional macros, labels, metadata conventions, or cleanup after this opening generated corpus.


### chunk_c50ca4a13a8d_0002 lines 1768-3515

# Chunk Research: chunk_c50ca4a13a8d_0002

Source path: `sources/nasm/test/avx512f.asm`
Line range: 1768-3515

## Scope

This chunk is part of NASM's AVX-512F assembly regression input. It contains 1,748 `testcase` macro invocations. Each line pairs an expected EVEX byte sequence with the Intel-syntax source instruction that should assemble to those bytes when `SRC` is defined, or emit those bytes directly when `BIN` is defined.

The file-level setup visible outside this chunk defines:

- `testcase` macro: under `BIN`, emits `db` bytes from the first argument; under `SRC`, emits the assembly instruction from the second argument.
- `bits 64`: all addressing and register forms in this chunk assume x86-64 mode.

## APIs and Data Forms

The local "API" used by every line is:

```asm
testcase { expected-bytes }, { instruction-operands }
```

The chunk exercises AVX-512F encoder support for:

- Scalar and packed floating-point compares: `vcmple_oqsd` continuation, `vcmp*_sd`, `vcmpss`, and the `vcmp*ss` predicate aliases.
- Unordered/ordered/equal/less/greater compare predicate aliases, including immediate predicate forms such as `vcmpss ...,0xab` and `...,0x7b`.
- Scalar unordered compare instructions: `vcomisd`, `vcomiss`.
- Masked memory compression/expansion: `vcompresspd`, `vcompressps`, `vexpandpd`, `vexpandps`.
- Floating/integer conversions: `vcvtdq2pd`, `vcvtdq2ps`, `vcvtpd2dq`, `vcvtpd2ps`, `vcvtpd2udq`, `vcvtph2ps`, `vcvtps2dq`, `vcvtps2pd`, `vcvtps2ph`, `vcvtps2udq`, `vcvtsd2si`, `vcvtsd2ss`, `vcvtsi2sd`, `vcvtsi2ss`, `vcvtss2sd`, `vcvtss2si`, `vcvttpd2dq`, `vcvttps2dq`, `vcvttsd2si`, `vcvttss2si`, `vcvtudq2pd`, and `vcvtudq2ps`.
- Division: `vdivpd`, `vdivps`, `vdivsd`, `vdivss`.
- Extract forms: `vextractf32x4`, `vextractf64x4`, `vextracti32x4`, `vextracti64x4`, `vextractps`.
- FMA families through most of `vfnmsub132ps`: `vfmadd*`, `vfmaddsub*`, `vfmsub*`, `vfmsubadd*`, `vfnmadd*`, and the start of `vfnmsub132*`.

Operand forms covered include:

- High-numbered vector registers: mostly `zmm30`, `zmm29`, `zmm28`, plus scalar `xmm30`, `xmm29`, `xmm28` and selected `ymm`/`xmm` conversion forms.
- Opmask registers and zeroing: `{k7}`, `{k7}{z}`, and compare destinations such as `k5{k7}`.
- Rounding and exception suppression decorators: `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`, and `{sae}`.
- Memory widths and broadcasts: `DWORD`, `QWORD`, `YWORD`, `ZWORD`, `{1to8}`, and `{1to16}`.
- EVEX compressed displacement edge cases, including positive and negative one-byte displacement limits and the first cases that require full displacement encoding: examples include `rdx+0x1fc`, `rdx+0x200`, `rdx-0x200`, `rdx-0x204`, `rdx+0x3f8`, `rdx+0x400`, `rdx-0x400`, `rdx-0x408`, `rdx+0x1fc0`, `rdx+0x2000`, `rdx-0x2000`, and `rdx-0x2040`.
- SIB addressing via `[rax+r14*8+0x123]`.
- General-purpose conversion sources/destinations including `eax`, `ebp`, `r13d`, `rax`, and `r8`.

## Control Flow

There is no runtime control flow in this chunk. The assembly source is a flat sequence of macro invocations. Effective behavior is controlled by compile-time preprocessor symbols:

- With `BIN`, each `testcase` emits only the expected byte list.
- With `SRC`, each `testcase` emits the corresponding instruction source.

The regression harness can compare the binary assembled from source instructions against the byte stream emitted from expected bytes. Any control flow is external to this file, in the NASM test driver.

## State

This chunk does not define labels, storage, mutable variables, or runtime state. Architectural registers and memory references are operands for assembler encoding tests only; they are not intended to execute as a coherent program.

Important encoded state dimensions under test:

- EVEX prefix fields for vector length, masking, broadcast/rounding, high registers, and opcode-map selection.
- Predicate immediates for compare aliases and generic compare instructions.
- ModRM/SIB/displacement encoding choices, especially EVEX tuple-type compressed displacement scaling.
- Register-size selection for integer conversion instructions.

## Dependencies

Internal dependencies:

- The `testcase` macro and `bits 64` directive defined near the top of `sources/nasm/test/avx512f.asm`.
- NASM parser and encoder support for AVX-512F Intel syntax, EVEX decorators, opmask syntax, broadcast syntax, and x86-64 addressing.

External/provenance dependencies visible from the file header:

- The test data was converted from GNU binutils GAS AVX-512F Intel-syntax tests.
- The surrounding NASM test infrastructure is expected to assemble this file in both source and byte-emission modes using the header arguments: `-fbin -oavx512f.bin -O0 -DSRC`.

## Risks and Edge Cases

- The range starts in the middle of the `vcmple_oqsd` group. Lines 1764-1767, outside this chunk, contain the register, `{sae}`, `[rcx]`, and SIB forms for that same instruction; this chunk only contains the trailing displacement boundary forms.
- The range ends in the middle of the `vfnmsub132ps` group. Lines 3516-3523, outside this chunk, continue its `ZWORD` and broadcast displacement boundary cases.
- Many cases intentionally differ by one EVEX prefix bit or displacement encoding size. Mechanical edits or reformatting can silently invalidate byte expectations.
- Duplicate-looking compare cases are intentional for alias coverage. For example, some aliases map to the same predicate immediate and byte sequence, so deduplication would weaken the test.
- EVEX compressed displacement boundaries depend on tuple type and element width. The same textual displacement threshold is not valid across all instruction classes.
- Scalar conversion instructions mix GPR widths and EVEX rounding decorators; parser ambiguity around `DWORD`/`QWORD` memory operands and 32-bit versus 64-bit GPRs is part of the coverage.

## Unresolved Cross-Chunk References

- Preceding chunk: completes earlier compare predicate groups and contains the first four `vcmple_oqsd` forms immediately before line 1768.
- Following chunk: completes `vfnmsub132ps`, then likely continues the remaining negative FMA/subtract scalar and packed groups.
- File-level merged research should connect this chunk with the top-level macro definition, test invocation contract, and any generated-report conventions for NASM test files.


### chunk_f5a111b7c643_0003 lines 3516-5263

# Chunk Research: chunk_f5a111b7c643_0003

Source path: `sources/nasm/test/avx512f.asm`
Line range: 3516-5263

## Scope And Role

This chunk is a middle slice of NASM's `avx512f` encoding test source. It contains only `testcase` macro invocations, not new macro definitions, labels, data structures, functions, or executable control logic beyond macro expansion. Each visible line pairs a literal expected byte sequence with one AVX-512F Intel-syntax instruction form.

The chunk begins in the middle of the `vfnmsub132ps` test group, at the memory-displacement and broadcast forms, and ends in the middle of the `vpsllvd` group. The visible range contains 1,748 testcase rows. It exercises EVEX encodings for high vector registers (`zmm30`, `zmm29`, `zmm28`), mask registers (`k1`, `k7`), zeroing masks, embedded rounding and SAE controls, broadcast forms, compressed displacement boundaries, gather/scatter addressing, immediate operands, scalar XMM forms, vector ZMM forms, and GPR/XMM move forms.

## APIs And Data Defined

The direct API surface is the existing two-argument `testcase` macro defined near the top of the file. In this chunk it is used as a data table:

- Argument 1 is the expected machine-code byte list, almost always beginning with EVEX prefix byte `0x62`.
- Argument 2 is the NASM source instruction expected to encode to those bytes.
- When assembled with `-DBIN`, the macro emits the literal bytes with `db`.
- When assembled with `-DSRC`, the macro emits the instruction itself.

Visible instruction coverage includes these families:

- Fused negative multiply-subtract: continuation of `vfnmsub132ps`, plus `vfnmsub132sd`, `vfnmsub132ss`, full `vfnmsub213*`, and full `vfnmsub231*` groups.
- Floating gather and exponent/mantissa operations: `vgatherdpd`, `vgatherdps`, `vgatherqpd`, `vgetexp*`, and `vgetmant*`.
- Insert, min/max, multiply, and move operations: `vinsertf32x4`, `vinsertf64x4`, `vinserti32x4`, `vinserti64x4`, `vinsertps`, `vmax*`, `vmin*`, `vmul*`, and a broad `vmov*` section.
- Packed integer arithmetic, logic, blend, compare, compress/expand, permute, gather, min/max, sign/zero-extension, multiply, OR, scatter, shuffle, and shift operations: `vpabs*`, `vpadd*`, `vpand*`, `vpblendm*`, `vpbroadcast*`, `vpcmp*` and pseudo-compare mnemonics, `vpcompressd`, `vpermd`, `vpermil*`, `vpermpd`, `vpermps`, `vpermq`, `vpexpand*`, `vpgather*`, `vpmax*`, `vpmin*`, `vpmovsx*`, `vpmovzx*`, `vpmul*`, `vpor*`, `vpscatter*`, `vpshufd`, `vpslld`, `vpsllq`, and the beginning of `vpsllvd`.

The test data also covers several operand classes:

- Register-register-register forms using high EVEX registers, commonly `zmm30,zmm29,zmm28` or scalar `xmm30,xmm29,xmm28`.
- Masking and zeroing forms such as `{k7}` and `{k7}{z}` for normal vector/scalar operations, and `{k1}` for gather/scatter memory masks.
- Embedded rounding controls `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}` and SAE-only forms `{sae}` where the instruction family allows them.
- Full-width memory operands such as `ZWORD [rcx]`, `YWORD [rcx]`, `OWORD [rcx]`, `QWORD [rcx]`, and `DWORD [rcx]`.
- Broadcast memory operands such as `QWORD [rcx]{1to8}` and `DWORD [rcx]{1to16}`.
- Complex SIB addressing through examples such as `[rax+r14*8+0x123]`, `[r14+zmm31*8+0x7b]`, `[r14+ymm31*8+0x7b]`, `[r9+zmm31*1+0x100]`, and `[rcx+zmm31*4+0x400]`.
- Compressed displacement boundary checks using pairs like `+0x1fc0` versus `+0x2000`, `-0x2000` versus `-0x2040`, `+0x3f8` versus `+0x400`, `-0x400` versus `-0x408`, `+0x1fc` versus `+0x200`, and `-0x200` versus `-0x204`.
- Immediate operands for insert, getmant, compare, permute, and shuffle forms, including examples like `0xab`, `0x7b`, and mode immediates on `vgetmant*`/`vpcmp*`.

## Control Flow

There is no branch or runtime control flow in the chunk. The effective build/test flow is macro-driven:

1. The file is assembled in 64-bit mode.
2. Each `testcase` invocation expands according to the active preprocessor symbol.
3. With `BIN`, NASM emits the byte list from the first macro argument, producing the expected binary stream.
4. With `SRC`, NASM assembles the instruction from the second macro argument, producing NASM's actual encoding.
5. The surrounding NASM test harness compares the two output streams, so any mismatch in EVEX prefix bits, opcode map, ModRM/SIB, displacement width, immediate byte, mask field, zeroing bit, broadcast bit, or rounding/SAE bit is detected as an encoding regression.

The row order is linear and grouped by mnemonic. There are no local labels or fall-through semantics; each line is an independent encoding assertion.

## State And Data Effects

The chunk has no mutable program state of its own. The apparent architectural effects of the listed instructions are not executed by the test; they are assembled as bytes. The important state is the generated binary output stream and NASM's parser/encoder state while processing EVEX operands.

State encoded by the visible test rows includes:

- EVEX prefix state: opcode-map selection, operand-size element type, vector length, EVEX.vvvv register fields, high-register extension bits, opmask fields, zeroing/merging behavior, broadcast/rounding/SAE bits, and compressed displacement scale.
- ModRM/SIB/displacement state: register-direct operands, base-only memory, complex base/index/scale forms, signed 8-bit compressed displacement encodings, and fallback 32-bit displacement encodings just outside compressed ranges.
- Immediate state: one-byte immediates for `vinsert*`, `vinsertps`, `vgetmant*`, `vpcmp*`, `vpermil*`, `vpermq`, and `vpshufd`.
- Operand-size state: XMM scalar and move forms, OWORD/YWORD/ZWORD memory widths, DWORD/QWORD scalar and broadcast widths, GPR move forms for `vmovd`/`vmovq`, and non-temporal store/load forms.

## Dependencies

- The chunk depends on the `testcase` macro and `bits 64` directive defined before the requested line range in the same file.
- It depends on NASM's AVX-512F parser and encoder recognizing Intel syntax, EVEX register names, opmask syntax, broadcast syntax, rounding/SAE modifiers, gather/scatter vector-index addressing, and explicit memory-size tokens such as `ZWORD`, `YWORD`, and `OWORD`.
- The file header states that the cases were converted from the GNU binutils GAS AVX-512F Intel-syntax test source. Correctness therefore depends on the converted byte lists remaining aligned with both NASM syntax and the upstream expected encodings.
- The surrounding test infrastructure is outside the chunk. It is responsible for assembling the file with the proper `-DBIN` and `-DSRC` modes and comparing generated binaries.
- The line range depends on earlier and later chunks for complete mnemonic groups: the requested range starts after earlier `vfnmsub132ps` register and base memory forms, and stops before the remaining `vpsllvd` displacement and broadcast rows.

## Risks And Invariants

- Byte-list fidelity is the central invariant. The first macro argument is the expected oracle, so changing a byte can mask or create an encoder regression.
- Source instruction fidelity is equally important. A typo in the second macro argument may still assemble but test a different operand form, mask behavior, displacement width, or EVEX bit.
- Many rows intentionally differ by one operand modifier or boundary displacement. Bulk edits can easily collapse coverage, especially the compressed displacement edge cases.
- Repeated gather/scatter rows appear intentional in this converted test data. Duplicate-looking lines such as repeated `[r14+zmm31*8+0x7b]` and `[r14+ymm31*8+0x7b]` cases should not be removed without checking the upstream generator and expected binary layout.
- Scalar forms commonly require `{k7}` in these rows, while vector forms often include unmasked, masked, zeroing, and SAE/rounding variants. Treating those patterns as interchangeable would lose coverage of EVEX aaa/z/RC/SAE encoding bits.
- Memory-size tokens are part of the test contract. Removing `ZWORD`, `YWORD`, `OWORD`, `QWORD`, or `DWORD` can change NASM's operand inference path.
- Pseudo-compare mnemonics such as `vpcmpeqd`, `vpcmpneqd`, `vpcmpnltuq`, and related signed/unsigned variants encode compare immediates. Their byte streams are tied to both mnemonic aliasing and immediate selection.
- The chunk is generated-style data. Manual reformatting should preserve line order because the binary stream comparison is positional.

## Unresolved Cross-Chunk References

- Lines before 3516 contain the start of the `vfnmsub132ps` group, including register, mask, zeroing, rounding, base memory, SIB memory, and initial broadcast forms. This chunk only sees its displacement-tail rows.
- Lines after 5263 contain the rest of `vpsllvd`, including the remaining displacement and broadcast variants beginning at line 5264.
- The `testcase` macro definition, file metadata, source provenance, and `bits 64` directive are outside the requested chunk but are required to interpret every row here.
- The final per-file coverage story for `avx512f.asm` requires neighboring chunks for earlier AVX-512F arithmetic/logic instructions and later shift/subtract/unpack/XOR/round/convert sections.
- The exact comparison harness and expected generated filenames are outside this chunk; they are referenced only indirectly by the file header and repository test framework.


### chunk_e06e2ac0cae1_0004 lines 5264-7000

# Chunk Research: chunk_e06e2ac0cae1_0004

Source path: `sources/nasm/test/avx512f.asm`
Line range: 5264-7000

## Scope

This chunk is the final slice of NASM's `avx512f.asm` binary/source test fixture. The file is not ordinary assembly meant to execute as a program; it is a sequence of `testcase` macro invocations where the first argument is the expected encoded byte stream and the second argument is the NASM source form that should assemble to those bytes.

The requested range starts inside the `vpsllvd` family and runs through the physical end of the file. It contains 1,737 `testcase` rows: 1,714 EVEX encodings beginning with `0x62`, 16 VEX.128/256 encodings beginning with `0xc5`, and 7 three-byte VEX encodings beginning with `0xc4`. No new macros, labels, sections, data directives outside `testcase`, or executable control-flow constructs are defined in this range.

The visible instruction coverage is broad AVX-512F tail coverage: vector integer shifts and rotates, subtract/xor/unpack/test/ternary logic, approximate reciprocal and reciprocal-square-root operations, scatter forms, shuffles and permutes, square root/subtract/compare/unpack floating-point forms, narrowing moves, conversion forms to and from unsigned integer GPRs, scale/fixup/round instructions, mask-register operations, compressed stores, extract and move forms, and final `vpermi2*` permutes.

## APIs And Data Defined

- The only local "API" used by this range is the `testcase` macro defined near the top of the file. Each row provides two parallel test artifacts: expected bytes for `BIN` mode and assembly source for `SRC` mode.
- The chunk does not define public symbols. Its data surface is the set of instruction encoding examples consumed by the NASM test harness.
- Most rows exercise high register numbers (`zmm30`, `zmm29`, `zmm28`, `xmm30`, `ymm31`, `r8`, `r13d`, `r14`) to force EVEX/VEX extension bits and ModRM/SIB encodings.
- Memory operands intentionally cover common addressing shapes: `[rcx]`, `[rax+r14*8+0x123]`, `[rdx+positive-boundary]`, `[rdx-negative-boundary]`, scaled indexed scatter operands such as `[r14+ymm31*8+0x7b]`, and broadcast forms such as `DWORD [rcx]{1to16}` or `QWORD [rcx]{1to8}`.
- Many families include the same canonical variants: unmasked register form, `{k7}` merge masking, `{k7}{z}` zero masking, full-width memory, broadcast memory, compressed disp8 boundary, and full disp32 fallback.
- Immediate-bearing families use values such as `0xab` and `0x7b` to cover immediate placement after ModRM/SIB/displacement bytes. This appears in shift immediates, shuffles, ternary logic, align, rounding, fixup, and rotate forms.
- Scalar floating-point forms cover XMM operands plus `{sae}` or rounding/exception-control variants where the instruction allows them.
- Mask-register operations at lines 6612-6634 cover `kandw`, `kandnw`, `korw`, `kxnorw`, `kxorw`, `knotw`, `kortestw`, `kshiftrw`, `kshiftlw`, `kmovw`, and `kunpckbw`.
- The final visible families are `vpermi2d`, `vpermi2q`, `vpermi2ps`, and `vpermi2pd`, ending exactly at line 7000 with a broadcast-memory `vpermi2pd` test.

Major instruction-family blocks in this range include:

- Integer shifts and arithmetic/logical vector operations: `vpsllvd`, `vpsllvq`, `vpsrad`, `vpsraq`, `vpsravd`, `vpsravq`, `vpsrld`, `vpsrlq`, `vpsrlvd`, `vpsrlvq`, `vpsubd`, `vpsubq`, `vpxord`, and `vpxorq`.
- Vector test, unpack, and ternary logic: `vptestmd`, `vptestmq`, `vpunpckhdq`, `vpunpckhqdq`, `vpunpckldq`, `vpunpcklqdq`, `vpternlogd`, and `vpternlogq`.
- Approximate math and standard FP operations: `vrcp14*`, `vrsqrt14*`, `vsqrt*`, `vsub*`, `vucomis*`, `vunpck*`, `vscalef*`, `vfixupimm*`, and `vrndscale*`.
- Permute, shuffle, align, extract, and move families: `vshuf*`, `vshuff*`, `vshufi*`, `vpermq`, `vpermpd`, `vpermt2*`, `vpermi2*`, `valignq`, `vextract*`, `vmovap*`, `vmovdqa*`, `vmovdqu*`, `vmovup*`, and `vpcompressq`.
- Conversion and narrowing forms: `vpmov*` signed/unsigned narrowing stores, `vcvtps2ph`, `vcvtsd2usi`, `vcvtss2usi`, `vcvtusi2sd`, `vcvtusi2ss`, `vcvttpd2udq`, `vcvttps2udq`, `vcvttsd2usi`, and `vcvttss2usi`.
- Rotate forms: `vprolvd`, `vprold`, `vprolvq`, `vprolq`, `vprorvd`, `vprord`, `vprorvq`, and `vprorq`.

## Control Flow

There is no runtime branch or loop inside this chunk. Control flow is supplied externally by the NASM test infrastructure and by the preprocessor conditions in the `testcase` macro:

1. The test is assembled with `-DSRC` to assemble the instruction operand forms in the second macro argument.
2. The same file may be assembled with `BIN` semantics so the macro emits the first argument as raw `db` bytes.
3. The test harness compares the assembler output for each source instruction against the expected bytes or uses the file as a corpus for encoding/disassembly validation.

The chunk's effective control-flow role is therefore table-driven. Every `testcase` row is an independent assertion that a specific NASM parser and encoder path chooses the exact EVEX/VEX prefix, opcode, ModRM/SIB, displacement, immediate, mask, broadcast, rounding, and SAE bits shown in the byte list.

## State And Data Effects

- The chunk has no mutable state and performs no runtime memory or register writes by itself.
- In `BIN` mode, rows emit bytes into the output binary through the `testcase` macro.
- In `SRC` mode, rows are assembled as instructions, but the file is a test artifact; the instructions are not organized into a callable routine and are not intended to execute safely.
- The meaningful state is test oracle state: the byte vectors encode expected assembler behavior for AVX-512F forms.
- Addressing operands such as `[rdx+0x1fc0]`, `[rdx+0x2000]`, `[rdx-0x2000]`, and `[rdx-0x2040]` are not runtime memory contracts here. They are chosen to test compressed displacement scaling and the transition from disp8 to disp32 encodings.
- Mask registers (`k1`, `k7`) and high vector/GPR registers are similarly encoding probes rather than runtime liveness assumptions.

## Dependencies

- The chunk depends on the `testcase` macro and `bits 64` directive defined earlier in `sources/nasm/test/avx512f.asm`.
- The file header states that the testcases were converted from GNU binutils GAS AVX-512F Intel-syntax tests by `gas2nasm.py`; the expected byte streams therefore depend on the original GAS corpus and the conversion script's fidelity.
- NASM's parser and encoder must support AVX-512F syntax including EVEX masks, zeroing masks, `{sae}`, rounding controls, broadcasts, compressed displacements, high vector registers, high GPRs, and opmask instructions.
- The test harness depends on the header directive `;Testname=avx512f; Arguments=-fbin -oavx512f.bin -O0 -DSRC; Files=stdout stderr avx512f.bin` outside this range to know how to run the file.
- For semantic interpretation, instruction definitions live outside this file in NASM's x86 instruction tables and encoder implementation. This chunk only supplies expected examples.

## Risks And Invariants

- The core invariant is exact byte/source pairing. A one-byte change can make a valid instruction assert the wrong EVEX prefix field, opcode map, ModRM register, displacement size, immediate placement, mask, broadcast, or rounding bit.
- Line order is part of maintainability rather than runtime behavior. The file is grouped by instruction family; moving rows will usually not change assembly output but can make comparison against the upstream GAS-derived corpus harder.
- The requested range begins in the middle of the `vpsllvd` block. A chunk-local family summary would miss earlier `vpsllvd` register and `[rcx]` forms unless it accounts for the previous chunk.
- Some duplicated-looking rows are likely intentional. The scatter blocks include duplicate byte/source pairs for first examples, so duplicate detection must not blindly delete them.
- Many boundary displacements are deliberately paired around EVEX compressed displacement limits. For example full-vector `ZWORD` forms use much larger scaled boundaries than scalar/broadcast `DWORD` or `QWORD` forms. Normalizing these constants would weaken the test.
- Register choices are deliberate. Replacing `zmm30`, `zmm29`, `zmm28`, `ymm31`, `r14`, `r13d`, or `r8` with lower registers can remove coverage for EVEX/VEX extension bits.
- The `vpmov*` families appear twice: first as compact register-to-register or register-to-memory narrowing examples, then later with expanded memory displacement coverage. These are complementary test blocks, not accidental repetition.
- The file ends without a special terminator after line 7000. Any appended tests would become part of the same macro-driven corpus and should preserve the expected-byte/source pairing style.

## Unresolved Cross-Chunk References

- Lines before 5264 contain the `testcase` macro, file-level run directive, source provenance comments, `bits 64`, and the beginning of the `vpsllvd` instruction family.
- Earlier chunks contain the AVX-512F arithmetic, comparison, conversion, mask, load/store, and other instruction families needed for a complete per-file view.
- NASM's actual AVX-512 encoder tables and parser code are outside this source file; this chunk cannot prove why a byte sequence is correct beyond documenting the expected oracle.
- The original binutils GAS test file and `gas2nasm.py` conversion behavior are outside this chunk, so upstream intent for duplicate scatter rows or family ordering is inferred from the local pattern.
- Because this is the final chunk of the file, there is no following source range after line 7000; unresolved context is all backward or external rather than forward within this file.

