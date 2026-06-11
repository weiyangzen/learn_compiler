# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmla-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpgt.s`
Positive MC test for SVE `cmpgt`, covering predicate result generation from vector/vector and vector/immediate forms. It checks `llvm-mc` encodings, `llvm-objdump` round-trips, feature gating (`+sve` or `+sme`), and `<unknown>` output when disassembling without SVE; study the element-size bits and the signed immediate range encoded here as `[-16, 15]`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmphi-diagnostics.s`
Negative assembler coverage for `cmphi` (unsigned-higher compare). It locks down restricted predicate rules (`p0..p7`, `/z` only), element-width validation, immediate range `[0, 127]`, and movprfx sequencing diagnostics; the main risk is brittle dependence on exact diagnostic wording and operand-class validation order.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmphi.s`
Positive encoding/disassembly test for `cmphi`, with same-width vector compares, narrow-vs-`.d` source forms, and immediates `#0` and `#127`. Its integration role is to guard unsigned compare-high encodings and canonical asm text across assembler/disassembler paths under SVE/SME feature flags.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmphs-diagnostics.s`
Diagnostic test for `cmphs` (unsigned-higher-or-same). It validates restricted predicates, `/z` predication, width matching, immediate range `[0,127]`, and movprfx incompatibility, ensuring the MC layer rejects structurally valid-looking but semantically illegal forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmphs.s`
Positive MC coverage for `cmphs` across vector/vector and vector/immediate encodings. Dependencies are the standard `llvm-mc`/`llvm-objdump`/`FileCheck` harness plus `+sve`/`+sme`; study this beside `cmphi.s` to see which opcode bits distinguish `>` from `>=`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmple-diagnostics.s`
Negative coverage for `cmple`, which is partly an aliasing surface over other compare opcodes. It checks restricted predicates, `/z` requirement, width compatibility, signed immediate bounds `[-16,15]`, and movprfx unpredictability, protecting both parser validation and alias-specific range checks.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmple.s`
Positive test for `cmple`; same-width register forms disassemble canonically as `cmpge` with swapped operands, while mixed-width-to-`.d` and immediate forms keep `cmple`. This file is important for alias policy, not just encoding correctness, so regressions could appear as textual disassembly changes even if binary encodings stay stable.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmplo-diagnostics.s`
Negative assembler test for `cmplo` (unsigned-lower). It enforces restricted predicate use, `/z` predication, width rules, immediate range `[0,127]`, and movprfx sequencing diagnostics; study it with `cmphi` because the alias relationship is encoded through operand reversal.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmplo.s`
Positive `cmplo` coverage showing same-width register forms canonicalize to `cmphi` with reversed operands, while mixed-width and immediate cases remain `cmplo`. The integration role is protecting alias emission and decode symmetry between compare-lower and compare-higher instruction families.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpls-diagnostics.s`
Negative test for `cmpls` (unsigned-lower-or-same). It checks the same structural constraints as sibling compare diagnostics, especially the `[0,127]` immediate domain and movprfx-unpredictable cases.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpls.s`
Positive MC test for `cmpls`; same-width vector/vector inputs disassemble as `cmphs` with reversed operands, while other forms preserve `cmpls`. This guards alias canonicalization, opcode selection, and feature gating in one place.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmplt-diagnostics.s`
Negative parser/validator coverage for signed `cmplt`. It verifies restricted predicates, `/z` use, width checks, signed immediate range `[-16,15]`, and movprfx sequencing errors, so it documents both operand legality and the assembler’s diagnostic contract.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmplt.s`
Positive test for signed `cmplt`; same-width register forms canonicalize to `cmpgt` with swapped operands, while `.d` mixed-width and immediate forms stay `cmplt`. Study notes: this file clearly separates alias-only behavior from genuinely distinct encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpne-diagnostics.s`
Negative coverage for `cmpne`. It checks restricted predicates, `/z` only predication, element width matching, signed immediate range `[-16,15]`, and movprfx unpredictability after both predicated and unpredicated `movprfx`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpne.s`
Positive MC test for `cmpne`, covering same-width vector compares, narrow-vs-`.d`, and signed immediate forms. Integration-wise it protects not-equal compare encoding tables and the disassembler’s willingness to print the same mnemonic rather than an alias.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cnot-diagnostics.s`
Small negative test for `cnot`, focusing only on restricted predicate range and element-width matching. It is a narrow parser regression test: if predicate-class or type-checking logic changes, this file will fail early.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cnot.s`
Positive test for `cnot` over `.b/.h/.s/.d`, plus explicit MOVPRFX compatibility cases that are allowed. Dependencies are the normal MC/disassembler harness; study `cnt.s` and `fabs.s` nearby because they share the same unary predicated vector shape.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cnt-diagnostics.s`
Negative test for predicated vector `cnt`, checking restricted predicate range and type consistency between destination and source. Its role is to pin operand-class diagnostics for the lane-popcount instruction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cnt.s`
Positive MC coverage for predicated vector `cnt` on `.b/.h/.s/.d`, plus MOVPRFX-compatible sequencing. This guards a unary predicated data-processing encoding family and ensures the disassembler retains the `cnt` mnemonic rather than collapsing to another alias.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cntb-diagnostics.s`
Negative test for scalar `cntb`, validating that the result must be an `x` register, `mul` immediates are `[1,16]`, and predicate-pattern operands reject bad numeric and symbolic forms. It exercises the parser for SVE pattern operands (`all`, `pow2`, numeric patterns) rather than vector typing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cntb.s`
Positive test for scalar `cntb` with default, `all`, `mul #16`, `pow2`, and numeric pattern `#28` spellings. Integration role: protects encoding of SVE vector-length-scaled scalar count instructions and their pattern-operand normalization.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cntd-diagnostics.s`
Negative coverage for `cntd`, mirroring `cntb-diagnostics.s` but for doubleword granularity. It mainly protects operand-class validation for result registers, `mul` immediates, and legal pattern tokens.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cntd.s`
Positive MC test for `cntd`, proving default spellings alias to `all`/`mul #1` and checking pattern encodings such as `pow2` and `#28`. Study it alongside `cntb/cnth/cntw` to see the top-byte opcode field variation by element size.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cnth-diagnostics.s`
Negative parser test for `cnth`, covering invalid destination registers, `mul` immediate bounds, and invalid predicate-pattern operands. It is structurally identical to other scalar count diagnostics and helps ensure shared parser helpers stay consistent.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cnth.s`
Positive encoding/disassembly test for `cnth`, including normalized `all` forms and alternate pattern operands. The file’s main value is regression coverage for scalar count-by-halfword encodings and canonical disassembly text.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cntp-diagnostics.s`
Negative test for `cntp`, concentrating on the destination register being an `x` register and on legal predicate operands. It checks that the first predicate is a full predicate register and not a typed/restricted variant that the instruction does not accept.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cntp.s`
Positive MC coverage for `cntp x0, p15, p0.{b,h,s,d}`. This is an integration test for predicate-popcount encoding across element widths and for the disassembler’s typed suffix emission on the counted predicate operand.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cntw-diagnostics.s`
Negative test for `cntw`, identical in structure to the other scalar `cnt*` diagnostics. It protects result-register typing, pattern validation, and `mul` immediate bounds.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cntw.s`
Positive coverage for `cntw`, exercising canonical omission of `all`/`mul #1` and alternate patterns like `pow2` and `#28`. It belongs to the vector-length-scaled scalar-count family and helps detect accidental opcode table drift by element size.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/compact-diagnostics.s`
Negative test for `compact`, focusing on restricted predicate syntax, allowed element widths, feature gating (`sme2p2`/`sve2p2` for `.b/.h`), and movprfx unpredictability. This file is notable because it mixes operand validation with architecture-version gating, not just SVE on/off checks.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/compact.s`
Positive test for `compact` only on `.s` and `.d`, and it expects failure even under plain `+sme`, documenting that the accepted features are `sve` or `sme2p2`. Integration role: regression coverage for newer feature gating and for disassembly of compaction operations.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/condition-codes.s`
Assembler alias test for SVE-specific condition-code names like `none`, `any`, `nlast`, `pmore`, and `tstop`. It does not require `+sve` because these are aliases over base AArch64 branch conditions, so it mainly protects mnemonic alias mapping and fixup generation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/condtion-code-diagnostics.s`
Single negative test for a misspelled alias, expecting a suggestion from `nfirst` to `nfrst`. Its role is diagnostic quality, and the filename typo itself is a minor maintenance hazard because it is easy to overlook in manifest scans.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cpy-diagnostics.s`
Large negative test for `cpy`, covering scalar-source width matching and the nontrivial immediate domains for `.b/.h/.s/.d` forms, including `lsl #8` encodable cases. This file mainly documents how `cpy` is parsed as an alias surface over SVE `mov`, so range logic is the highest-risk area.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cpy.s`
Positive test showing `cpy` disassembles canonically as `mov` for scalar-register, scalar-element, and immediate forms, including modulo-style negative-immediate reinterpretations and permissive `/m` predicates up to `p15`. Integration role: guards aliasing, immediate normalization, and MOVPRFX-compatible sequences that should remain legal.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ctermeq-diagnostics.s`
Negative test for `ctermeq`, validating legal scalar-register classes for 32-bit and 64-bit forms. It ensures stack-pointer and mixed-width pairings are rejected cleanly.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ctermeq.s`
Positive MC coverage for `ctermeq` on `w`/`x` registers and their zero-register forms. It is a compact regression test for termination-compare encoding and the feature gate `sve or sme`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ctermne-diagnostics.s`
Negative counterpart for `ctermne`, with the same scalar operand-class checks as `ctermeq-diagnostics.s`. This mainly protects operand-type validation in another encoding of the same termination-control family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ctermne.s`
Positive test for `ctermne` on both 32-bit and 64-bit scalar registers, including zero registers. It guards encoding differences from `ctermeq` while reusing the same standard MC/disassembler harness.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/decb-diagnostics.s`
Negative test for scalar `decb`, validating the result register must be `x`, `mul` immediate bounds are `[1,16]`, and pattern operands reject illegal named and numeric variants. This is parser-heavy coverage for SVE vector-length decrement syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/decb.s`
Positive test for `decb` across default `all`, `pow2`, named `vl*` patterns, and raw numeric pattern codes like `#14` and `#28`. Study notes: the file documents the assembler’s acceptance of both semantic pattern names and encoded numeric aliases.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/decd-diagnostics.s`
Negative parser test for `decd`, structurally the same as other `dec*` diagnostics. It protects result-register typing and the mapping from accepted pattern operands to encodable values.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/decd.s`
Positive MC coverage for `decd` across `all`, `pow2`, `vl1..vl256`, and numeric pattern spellings. Its integration role is to keep scalar decrement-by-doubleword encodings and pattern normalization stable.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/dech-diagnostics.s`
Negative test for `dech`, covering invalid destinations, `mul` immediate range, and illegal pattern operands. It is another shared-parser regression file for vector-length-scaled scalar decrement instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/dech.s`
Positive encoding/disassembly test for `dech`, with the same pattern space as the other `dec*` files. Compare it with `decb/decd/decw` to understand how element-size selection changes opcode fields while preserving syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/decp-diagnostics.s`
Negative coverage for `decp`, checking destination register classes (`x` scalar or typed `z` forms only), valid typed predicate operands, and a special predicated-MOVPRFX unpredictability diagnostic. This file is important because it distinguishes plain predicate registers from typed ones more sharply than many neighboring tests.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/decp.s`
Positive test for `decp` on scalar and vector destinations, with canonicalization from bare `p15` to `p15.{h,s,d}` for vector destinations and an allowed unpredicated MOVPRFX sequence. Integration role: protects typed-predicate printing and mixed scalar/vector decrement-by-predicate encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/decw-diagnostics.s`
Negative parser test for `decw`, mirroring the other decrement diagnostics. It verifies destination typing plus legal `mul` and pattern operands.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/decw.s`
Positive MC coverage for `decw` across default, `pow2`, `vl*`, and numeric patterns. It guards the scalar decrement-by-word instruction family and the assembler’s pattern-name normalization.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/directive-arch-negative.s`
Directive-level negative test proving `.arch armv9-a+nosve` also disables `sve2`, so an SVE2 instruction still errors after `nosve`. This is configuration-surface coverage rather than instruction coverage, and it matters for feature implication rules in the assembler state machine.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/directive-arch.s`
Positive directive test for `.arch armv8-a+sve` and `.arch armv8-a+sve2`, verifying that enabling `sve2` also implies `sve`. It is a minimal but important integration check for feature propagation in the target parser.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/directive-arch_extension-negative.s`
Negative test for `.arch_extension sve2+nosve`, confirming `nosve` suppresses both SVE and SVE2 availability for later instructions. The file protects extension-merging semantics, which are easy to regress when feature implication tables change.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/directive-arch_extension.s`
Positive directive test showing `.arch_extension sve` enables SVE, `.arch_extension sve2` after `nosve` re-enables implied SVE, and `.arch_extension nosve2` does not disable plain SVE. This documents subtle one-way feature implications in assembler directive handling.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/directive-cpu-negative.s`
Negative `.cpu` test proving `generic+sve2+nosve` leaves SVE and SVE2 instructions unavailable. It is the CPU-string analogue of the `.arch`/`.arch_extension` negative tests and guards consistent feature implication across configuration entry points.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/directive-cpu.s`
Positive `.cpu` test for `generic+sve`, `generic+sve2`, and `generic+sve2+nosve2`, ensuring SVE stays enabled when only SVE2 is disabled. Integration role: consistent feature-state behavior across CPU-string parsing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/dot-req-diagnostics.s`
Negative test for `.req` aliases bound to typed SVE predicate/vector registers, which should be rejected because aliases must target untyped `pN`/`zN`. This is purely parser-quality coverage for register alias definitions, not instruction encoding.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/dot-req.s`
Positive `.req` coverage showing untyped SVE register aliases like `pbar .req p1` and `zbar .req z1` are valid and can later be used with typed suffixes at instruction sites. It protects the split between alias definition syntax and later element-type qualification.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/dup-diagnostics.s`
Extensive negative coverage for `dup`, checking scalar-source legality, immediate domains per element width, invalid scalar-element operands, out-of-range lane indices, and movprfx restrictions. This is one of the denser parser tests in the subset because `dup` spans several aliasing and encoding subforms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/dup.s`
Positive test showing `dup` disassembles canonically as `mov` for scalar-register, immediate, and lane-broadcast forms, including reinterpretation of out-of-range negative immediates into in-range element values. It is a key alias/normalization regression file for SVE broadcast semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/dupm-diagnostics.s`
Negative test for `dupm`, focused on whether immediates are valid logical immediates for the chosen element width and on movprfx sequencing restrictions. It documents that the operand is not an arbitrary integer but must fit the logical-immediate encoder.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/dupm.s`
Positive MC coverage for `dupm` across byte-, halfword-, word-, and doubleword-repeated logical immediates, with canonical disassembly often collapsing wider repeated constants back to smaller-pattern spellings. This guards logical-immediate canonicalization and encoding reuse across widths.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/eon-diagnostics.s`
Negative test for immediate `eon`, checking logical-immediate validity, tied operand equality between destination and source, and predicated-MOVPRFX restrictions. It highlights that `eon` is represented through complemented-immediate logic, so canonicalization bugs are a realistic risk.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/eon.s`
Positive `eon` coverage showing disassembly canonicalizes to `eor` with the complemented immediate, in both “input was complement” and “input was direct” spellings. Integration role: protects aliasing, logical-immediate inversion, and legal unpredicated MOVPRFX sequencing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/eor-diagnostics.s`
Large negative test for `eor`, spanning logical-immediate validity, tied operand rules for immediate and predicated vector forms, width matching, restricted predicate ranges, predicate-register `.b` requirements, `/z` vs `/m` behavior for predicate-result forms, and movprfx constraints. It is both a parser regression suite and an implicit specification of the instruction’s overloaded syntax families.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/eor.s`
Positive coverage for `eor` immediate, unpredicated vector, predicated vector, and predicate-result forms; it also checks aliasing to `not` when predicate operands match. This file is central for SVE boolean-operation coverage because it exercises multiple instruction classes sharing the `eor` mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/eors-diagnostics.s`
Negative test for `eors` predicate-result forms, ensuring only `.b` predicates are accepted and only `/z` predication is legal. It is a narrow parser contract file for the flag-setting/predicate-setting variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/eors.s`
Positive test for `eors` predicate-result encodings, including aliasing to `nots` when the two source predicates match. Its role is to protect opcode selection and canonical disassembly within the predicate boolean subset.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/eorv-diagnostics.s`
Negative coverage for reduction `eorv`, checking legal result register width, restricted predicate syntax, and movprfx sequencing. This file mainly protects operand-shape validation for scalar reductions from vector lanes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/eorv.s`
Positive MC test for `eorv` on `.b/.h/.s/.d`, reducing a vector under predicate control to a scalar FP/SIMD register element. Integration role: regression coverage for reduction encodings and typed destination printing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ext-diagnostics.s`
Negative test for `ext`, validating tied destination/source operands, `.b`-only width support, byte-offset range `[0,255]`, and predicated-MOVPRFX restrictions. It documents that `ext` is byte-oriented even in SVE and not generalized to wider element suffixes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ext.s`
Positive test for `ext z31.b, z31.b, z0.b, #imm` at the range endpoints plus a legal unpredicated MOVPRFX sequence. This guards byte-extract encoding and the exact immediate field layout.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fabd-diagnostics.s`
Negative test for predicated floating absolute difference `fabd`, covering tied destination/source, allowed widths (`.h/.s/.d`), and restricted predicates. It is a concise validator for a standard predicated FP binary operation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fabd.s`
Positive MC coverage for `fabd` on `.h/.s/.d`, plus MOVPRFX-compatible sequences. Dependencies are the usual MC/disassembly harness; study this next to `fadd.s` and `fabs.s` to see the shared predicated-FP encoding skeleton.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fabs-diagnostics.s`
Negative test for predicated `fabs`, checking restricted predicate range and disallowing `.b` or mismatched widths. Its main role is to pin operand-class checks for unary FP predicated operations.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fabs.s`
Positive encoding/disassembly test for `fabs` on `.h/.s/.d`, including legal MOVPRFX sequencing. This file is a straightforward unary FP regression guard for the AArch64 SVE MC tables.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/facge-diagnostics.s`
Negative test for `facge`, showing `.b` predicate-result forms are invalid and floating-point literals are not accepted. It also checks movprfx unpredictability, documenting that the instruction only exists for FP element widths with vector sources.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/facge.s`
Positive MC test for `facge` on `.h/.s/.d` predicate results. Its integration role is to protect absolute-compare-greater-or-equal encodings and the `p0/z` compare-result syntax under SVE/SME feature gates.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/facgt-diagnostics.s`
Negative counterpart for `facgt`, with the same invalid `.b` predicate-result and unexpected floating-literal checks plus movprfx restrictions. It keeps parser behavior aligned across the absolute-compare instruction family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/facgt.s`
Positive test for `facgt` on `.h/.s/.d`. Study it beside `facge.s` to identify the opcode-field change between `>` and `>=` absolute compare predicates.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/facle-diagnostics.s`
Negative test for `facle`, again rejecting `.b` predicate-result forms and FP literals, and checking movprfx sequencing. This file matters because `facle` is mostly an alias surface over `facge` with reversed operands.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/facle.s`
Positive test for `facle`; disassembly canonicalizes same-width forms to `facge` with reversed operands. Its main value is alias-policy regression coverage for absolute floating less-or-equal compares.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/faclt-diagnostics.s`
Negative coverage for `faclt`, mirroring `facle-diagnostics.s`: invalid `.b` predicate-result forms, no FP literals, and movprfx restrictions. It protects the parser side of the alias pair with `facgt`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/faclt.s`
Positive test for `faclt`, where same-width register comparisons disassemble as `facgt` with operands swapped. This is another alias/canonicalization regression file more than a unique encoding file.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fadd-diagnostics.s`
Broad negative test for `fadd`, covering legal immediate FP literals (`0.5` or `1.0` only), tied operands in predicated forms, element-width restrictions, restricted predicate range, and movprfx constraints for both predicated and unpredicated binary forms. It is a good study file for the many syntax variants of one SVE FP opcode family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fadd.s`
Positive coverage for predicated-immediate, predicated-register, and unpredicated `fadd` on `.h/.s/.d`, with canonical printing of accepted FP literals and legal MOVPRFX sequences. Integration role: protects immediate-literal decoding, predicated FP binary encodings, and distinct unpredicated forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fadda-diagnostics.s`
Negative test for `fadda`, checking scalar accumulator type legality, tied destination/accumulator operands, restricted predicate range, and movprfx incompatibility. Since `fadda` reduces under a predicate into a scalar FP register, operand-shape mistakes are the main risk.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fadda.s`
Positive MC coverage for `fadda` on `.h/.s/.d`, and notably it requires plain `sve` rather than `sve or sme`. This file is as much a feature-gating regression test as an encoding test.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/faddv-diagnostics.s`
Negative test for `faddv`, validating result-register class, restricted predicate syntax, and movprfx restrictions. It is the vector-to-scalar reduction analogue of `fadda-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/faddv.s`
Positive test for `faddv` reductions on `.h/.s/.d`. Integration role: regression coverage for reduction encodings and for typed scalar result printing under SVE/SME.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcadd-diagnostics.s`
Negative coverage for complex add `fcadd`, enforcing tied destination/source, restricted predicate range, and legal complex rotations (`90` or `270` only). This file documents that rotation validation is a first-class parser concern for complex arithmetic opcodes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcadd.s`
Positive MC test for `fcadd` on `.h/.s/.d`, with both `#90` and `#270` rotation encodings plus legal MOVPRFX sequences. It protects complex-arithmetic opcode fields and canonical rotation printing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmeq-diagnostics.s`
Negative test for `fcmeq`, rejecting `.b` predicate results and requiring the only valid FP literal to be `#0.0`; it also checks movprfx restrictions for both immediate and register forms. This documents the scalar-zero special case in floating compare parsing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmeq.s`
Positive coverage for `fcmeq` with `#0.0` and register/register forms on `.h/.s/.d`. The integration role is to guard compare-against-zero special encodings separately from general compare-register encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmge-diagnostics.s`
Negative test for `fcmge`, with the same invalid `.b` predicate-result check, literal restriction to `#0.0`, and movprfx diagnostics. It protects the parser contract for ordered FP compare-greater-or-equal.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmge.s`
Positive MC coverage for `fcmge` on `.h/.s/.d`, across zero-immediate and register forms. Study it alongside `fcmle.s` because the latter largely aliases back to this encoding family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmgt-diagnostics.s`
Negative counterpart for `fcmgt`, again rejecting `.b` predicate results, enforcing `#0.0` for immediate forms, and checking movprfx sequencing. This keeps parser behavior aligned within the FP compare family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmgt.s`
Positive test for `fcmgt` with zero-immediate and register forms on `.h/.s/.d`. Its integration role is straightforward encoding/disassembly protection for ordered greater-than FP comparisons.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmle-diagnostics.s`
Negative test for `fcmle`, mirroring `fcmge-diagnostics.s` but for the alias-facing mnemonic. It rejects invalid predicate widths, nonzero literals, and illegal movprfx-following sequences.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmle.s`
Positive `fcmle` coverage; immediate `#0.0` forms stay `fcmle`, while register/register forms disassemble canonically as `fcmge` with reversed operands. This makes alias behavior the key study point.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmlt-diagnostics.s`
Negative test for `fcmlt`, same structure as `fcmle-diagnostics.s`: invalid `.b` predicate-result forms, zero-literal requirement, and movprfx restrictions. It protects the less-than alias surface over `fcmgt`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmlt.s`
Positive test for `fcmlt`, with immediate-zero forms printed as entered and register forms canonicalized to `fcmgt` with swapped operands. Integration role: alias-policy and encoding regression protection.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmne-diagnostics.s`
Negative test for `fcmne`, rejecting `.b` predicate-result forms, forcing `#0.0` as the only legal literal, and checking movprfx constraints. It covers the not-equal branch of the FP compare-against-zero family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmne.s`
Positive MC coverage for `fcmne` zero-immediate and register forms across `.h/.s/.d`. This guards the compare-not-equal encoding family and keeps its textual disassembly stable.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmuo-diagnostics.s`
Negative test for `fcmuo`, mainly proving FP literals are not accepted and `.b` predicate-result forms are illegal, plus movprfx restrictions. It is a smaller validator for unordered FP compare parsing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmuo.s`
Positive test for `fcmuo` on `.h/.s/.d` register/register forms. Integration role: regression coverage for unordered floating compare encodings and feature gating under SVE/SME.
