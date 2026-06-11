# Research: sources/llvm-project/llvm/test/TableGen/x86-fold-tables.inc

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/TableGen/x86-fold-tables.inc`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/TableGen/x86-fold-tables.inc/chunk-216c68377a67-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/test/TableGen/x86-fold-tables.inc/chunk-216c68377a67-00002-of-00003_research.md` |
| 3 | 524288-593748 | `Docs/researches/chunks/sources/llvm-project/llvm/test/TableGen/x86-fold-tables.inc/chunk-216c68377a67-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-216c68377a67-00001-of-00003`

## `sources/llvm-project/llvm/test/TableGen/x86-fold-tables.inc`

This chunk is a generated-looking C++ include fragment defining static `X86FoldTableEntry` arrays for X86 instruction folding tests. The visible content maps register-form opcodes to memory-form opcodes and annotates fold behavior with table flags. It is test data, not executable logic by itself.

Important symbols are `Table2Addr`, `Table0`, `Table1`, `Table2`, and the beginning of `Table3`. Each entry has the shape `{X86::<reg opcode>, X86::<mem opcode>, <flags>}`. The opcode namespace `X86::` is external to this file and must come from LLVM X86 instruction definitions. The entry type `X86FoldTableEntry` and flags such as `TB_NO_REVERSE`, `TB_FOLDED_LOAD`, `TB_FOLDED_STORE`, `TB_NO_FORWARD`, `TB_ALIGN_16`, `TB_ALIGN_32`, and `TB_ALIGN_64` are also defined elsewhere.

`Table2Addr` covers two-address register-to-memory update forms, mostly arithmetic/logic/shift/rotate instructions like `ADD`, `ADC`, `AND`, `SUB`, `XOR`, `INC`, `DEC`, `NEG`, `NOT`, and bit-test operations. Its entries are consistently marked `TB_NO_REVERSE`, indicating these folds should not be inverted back through the same table.

`Table0` mixes folded load and folded store cases. It includes call/jump/push/load-like operations marked `TB_FOLDED_LOAD`, store-like moves and extracts marked `TB_FOLDED_STORE`, and alignment-sensitive vector stores marked with `TB_ALIGN_*`. Several move stores also include `TB_NO_REVERSE`, likely because their memory form is not semantically reversible to the listed register form.

`Table1` maps one explicit register operand to memory forms, including scalar integer ops with `_ND` and `_NF_ND` variants, BMI/TBM/LZCNT/POPCNT-style scalar ops, scalar/vector conversion ops, MMX/SSE load forms, mask-register moves, broadcasts, expands, comparisons, conversions, and many AVX/AVX512 families. Many entries use flag `0`; exceptions mark alignment-sensitive legacy SSE/MMX memory operands or `TB_NO_REVERSE` for forms whose register/memory operand positions or semantics are not symmetric.

`Table2` is a larger two-register-to-register/memory folding table. It includes scalar integer `rr` to `rm` forms, SSE/MMX packed arithmetic, AES/SHA/GFNI, BMI/CRC, AVX and AVX512 vector arithmetic, comparison, conversion, permutation, broadcast, masked, and embedded rounding/intrinsic variants. It uses `TB_ALIGN_16` for many legacy SSE packed memory operands, `TB_NO_REVERSE` for asymmetric scalar/intrinsic/conversion/broadcast/expand forms, and combined alignment/no-reverse flags for masked aligned moves.

`Table3` begins a masked AVX512-oriented table with `k`/`kz` opcode variants. It continues the same reg-to-memory fold mapping pattern for masked arithmetic, comparisons, conversions, broadcasts, moves, FMA families, reductions, sqrt/reciprocal operations, and packed integer/vector operations. The visible chunk ends mid-entry at `{X86`, so the table is incomplete in this prompt.

Dependencies are entirely on LLVM X86 backend-generated opcode enums and the fold-table test harness that consumes these arrays. The file’s integration role is to provide expected fold-table contents for TableGen/X86 folding behavior validation. Any opcode rename, new instruction definition, or change in fold legality/alignment semantics can require corresponding updates here.

Main risks are table drift and subtle flag mistakes. A wrong `TB_NO_REVERSE` can allow or forbid reverse folding incorrectly; a missing `TB_ALIGN_*` can misrepresent aligned memory requirements; confusing `rm`, `mr`, `mi`, `mri`, `mk`, and `mkz` forms can silently encode the wrong operand role. Because this is a partial chunk, do not assume final table sizes, closing braces, or all instruction families present in the complete file.

Study notes: read entries by suffix convention first. `rr`/`ri`/`rri` forms are register-source variants, while `rm`/`mi`/`mri`/`mr` are memory-operand variants. `_NF`, `_ND`, `_Int`, `_EVEX`, `Z128/Z256/Z`, `k`, and `kz` distinguish semantic or encoding variants that must remain paired with the matching memory opcode.

### Chunk 2: `chunk-216c68377a67-00002-of-00003`

## `sources/llvm-project/llvm/test/TableGen/x86-fold-tables.inc`

This chunk is generated-looking C++ test data for LLVM X86 TableGen fold tables. It defines static `X86FoldTableEntry` arrays mapping register-register opcodes to equivalent register-memory opcodes, plus fold flags describing legality and broadcast width.

Important symbols visible:
- `Table4[]`: large register-to-memory folding table for masked/non-zeroing AVX/AVX512-style instructions, including BF16/PH, packed integer, permute, FMA, min/max, shifts, ternary logic, sqrt/rsqrt/rcp, and scalar `_Int` variants.
- `BroadcastTable1[]` through `BroadcastTable4[]`: folding tables for memory broadcast forms, mapping `rr`, `rrk`, `rrkz`, `rk`, etc. forms to `rmb`, `rmbk`, `rmbkz`, `mb`, `mbk`, or `mbkz` variants.
- `X86::...`: opcode enum constants from the X86 backend instruction namespace.
- Flags:
  - `0`: ordinary reversible fold entry.
  - `TB_NO_REVERSE`: fold is allowed but reverse transform should not be generated, commonly visible on scalar or special forms in this chunk.
  - `TB_BCAST_W`, `TB_BCAST_D`, `TB_BCAST_Q`, `TB_BCAST_SH`, `TB_BCAST_SS`, `TB_BCAST_SD`: broadcast memory element size/type metadata.

Dependencies are implicit: this file requires `X86FoldTableEntry`, `X86::` opcode definitions, and fold flag constants to be declared by including test/generated context. The chunk itself contains no functions, includes, or control flow.

Integration role: these arrays are likely consumed by a TableGen/X86 fold-table test to verify generated instruction folding metadata. The table encodes ABI/binary-tooling-relevant instruction selection behavior: whether a register operand can be folded into a memory operand and whether EVEX broadcast forms are valid.

Risk areas:
- Entries are highly repetitive and easy to mispair, especially suffix families like `rrk`/`rmk`, `rrkz`/`rmkz`, `rmbk`/`rmbkz`.
- Broadcast flags must match element semantics; e.g. `PD` usually uses `TB_BCAST_SD`, `PS` uses `TB_BCAST_SS`, packed integer D/Q use `TB_BCAST_D/Q`, PH/BF16 use `TB_BCAST_SH`.
- `TB_NO_REVERSE` is semantically important; accidentally omitting it could permit invalid reverse folding.
- This is a partial file view: earlier table declarations and later `BroadcastTable4` continuation are not visible, so table completeness and consumers cannot be confirmed here.

Study notes:
- Read opcode suffixes systematically: `rr` means register-register, `rm` register-memory, `rmb` broadcast memory, `k` mask, `kz` zeroing mask, `i` immediate.
- Compare corresponding tables by mask mode: `Table4` covers non-broadcast masked fold forms, while `BroadcastTable*` cover broadcast-capable memory operands.
- Families appear grouped alphabetically by mnemonic, which helps audit missing width variants (`128`, `256`, full vector) and mask variants.

### Chunk 3: `chunk-216c68377a67-00003-of-00003`

## `sources/llvm-project/llvm/test/TableGen/x86-fold-tables.inc`

This chunk is a generated/static X86 folding-table include used by LLVM TableGen-related tests. The visible code is pure data: large C++ initializer lists mapping X86 register-form opcodes to equivalent memory/broadcast-form opcodes, plus an exclusion list for instructions that should not be treated as foldable under same-mask constraints.

Important symbols visible:

- `X86::...`: opcode enum constants from LLVM’s X86 target instruction namespace.
- `TB_BCAST_SS`, `TB_BCAST_SD`, `TB_BCAST_SH`, `TB_BCAST_D`, `TB_BCAST_Q`: broadcast-kind tags associated with each fold mapping.
- The first visible table entries have shape `{ RegOpcode, MemBroadcastOpcode, BroadcastKind }`.
- `NonFoldableWithSameMaskTable[]`: `static const unsigned` array of opcode IDs that are explicitly non-foldable even when mask forms appear similar.

The fold mappings are dominated by AVX-512-style masked/vector instructions: BF16, FP16, packed single/double, integer dot-product, min/max, shuffle, permute, ternary logic, unpack, arithmetic, and logical operations. Naming suffixes encode operand forms and masking variants: `rr`, `rk`, `rkz`, `rmb`, `mbk`, `rmbkz`, etc. Broadcast kind must match the scalar element size: `SS` for scalar float, `SD` for scalar double, `SH` for half/BF16, `D` for 32-bit integer, and `Q` for 64-bit integer.

`NonFoldableWithSameMaskTable` lists operations where a register-form instruction should not be folded to a memory form merely because a same-mask memory opcode exists. Visible examples include broadcasts, expands, inserts, permutes, shuffles, unpack/pack operations, GFNI affine ops, conflict detection, and several immediate shuffle forms. This table likely protects semantic cases where memory operands, broadcasts, lane selection, implicit duplication, or element ordering make naive folding invalid.

Dependencies are implicit: this include depends on X86 opcode enum declarations and broadcast tag constants defined elsewhere in the LLVM X86 backend/test harness. The chunk itself has no functions, control flow, includes, or macros visible.

Integration role: this file acts as an expected/static reference table for TableGen validation of X86 fold-table generation. It is ABI/binary-tooling relevant because incorrect fold mappings can cause assemblers, disassemblers, instruction selectors, or machine optimizers to choose invalid memory forms or miss legal folds.

Risks and maintenance notes:

- The table is highly mechanical; single-entry mistakes are hard to notice by review.
- Masked zeroing variants (`kz`) must map only to matching `kz` memory forms.
- Broadcast kind mismatches are correctness bugs, not cosmetic issues.
- Instructions listed in both foldable and non-foldable contexts need careful interpretation; the non-foldable table is specifically about same-mask folding constraints.
- Because this is a partial chunk, surrounding declarations, table names, generation comments, and consumers are not visible and should not be assumed.

Study notes: read opcode suffixes systematically. First identify element type (`PS`, `PD`, `PH`, `BF16`, `DZ`, `QZ`), then vector width (`128`, `256`, or implicit full width), then operand/mask suffix (`rrk`, `rkz`, `rmbkz`), then confirm the broadcast tag matches the element width.
