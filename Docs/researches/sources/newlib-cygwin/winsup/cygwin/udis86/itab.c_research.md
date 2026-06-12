# Research: sources/newlib-cygwin/winsup/cygwin/udis86/itab.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d4c68046b643_0001: lines 1-7045
- chunk_24b857ee6048_0002: lines 7046-8404

## Synthesized Findings

### chunk_d4c68046b643_0001 lines 1-7045

# Chunk Research: chunk_d4c68046b643_0001

Source: `sources/newlib-cygwin/winsup/cygwin/udis86/itab.c`
Line range: 1-7045

## Scope

This chunk covers the generated udis86 instruction decode tables from the start of `itab.c` through the first 747 entries of `ud_itab[]`. The file begins with a generator warning, includes `winsup.h` and `decode.h`, defines the local `GROUP(n)` tag helper, defines all lookup-table arrays used by the decoder, publishes the root table and lookup-table registry, defines operand shorthand macros, and starts the public instruction metadata array.

The chunk ends inside `const struct ud_itab_entry ud_itab[]`: line 7045 is entry `/* 0746 */`, so later instruction entries, the closing brace for `ud_itab[]`, and `ud_mnemonics_str[]` are outside this chunk.

## APIs And Data Exports

- `GROUP(n)` is a private macro that encodes a lookup-table reference by setting bit `0x8000` on a table-list index. Decoder code strips this bit before indexing `ud_lookup_table_list`.
- `static const uint16_t ud_itab__1[]` through `static const uint16_t ud_itab__1132[]` are generated internal lookup tables. Their elements are either direct instruction indices into `ud_itab[]`, zero for invalid/missing decode paths, or `GROUP(...)` references to another lookup table.
- `const uint16_t ud_itab__0[]` is the exported root primary-opcode table. It has 256 slots for one-byte opcodes; direct values index `ud_itab[]`, while grouped values dispatch into extension tables such as `0f`, x87, `/reg`, `/rm`, mode, operand-size, address-size, vendor, and SSE-prefix tables.
- `const struct ud_lookup_table_list_entry ud_lookup_table_list[]` publishes all 1,133 lookup tables, indexed `000` through `1132`. Each entry binds a `uint16_t` table pointer, a `UD_TAB__OPC_*` discriminator, and a short metadata string such as `"table0"`, `"0f"`, `"/reg"`, `"/mod"`, `"/sse"`, `"intel"`, or `"amd"`.
- Operand shorthand macros `O_*` map generated operand names to `struct ud_itab_entry_operand` initializers, pairing `enum ud_operand_code` values with `enum ud_operand_size` values. Examples include `O_Eb`, `O_Gv`, `O_Mq`, `O_ST0`, `O_sIz`, and `O_NONE`.
- `const struct ud_itab_entry ud_itab[]` begins at line 6298. Entries in this chunk run from `/* 0000 */` through `/* 0746 */`. Each entry stores a mnemonic code, up to three operand descriptors, and a prefix-constraint bitmask.

The declared shapes of these exports come from `decode.h`: `struct ud_lookup_table_list_entry` contains `table`, `type`, and `meta`; `struct ud_itab_entry` contains `mnemonic`, `operand1`, `operand2`, `operand3`, and `prefix`.

## Control Flow

There are no executable functions in this chunk. Runtime control flow is table-driven by `decode.c`.

The decoder starts with `ud_lookup_table_list[0]`, which points at `ud_itab__0`. A selected table slot containing a non-`GROUP` value is passed to `decode_insn()` as an index into `ud_itab[]`. A selected table slot containing `GROUP(n)` is resolved by masking off `0x8000`, loading `ud_lookup_table_list[n]`, computing a new index according to that table's `UD_TAB__OPC_*` type, and recursing until a direct instruction index is reached.

The visible table types drive these decisions:

- `UD_TAB__OPC_TABLE`: consume another opcode byte and index a 256-entry opcode table.
- `UD_TAB__OPC_MOD`: choose memory/register form using ModRM `mod`.
- `UD_TAB__OPC_MODE`: choose non-64-bit versus 64-bit decoding mode.
- `UD_TAB__OPC_OSIZE`: choose by effective operand size.
- `UD_TAB__OPC_ASIZE`: choose by effective address size.
- `UD_TAB__OPC_X87`: choose an x87 register opcode by `modrm - 0xC0`.
- `UD_TAB__OPC_VENDOR`: choose AMD or Intel interpretation, with `UD_VENDOR_ANY` selecting the first valid slot.
- `UD_TAB__OPC_RM` and `UD_TAB__OPC_REG`: choose by ModRM `rm` or `reg`.
- `UD_TAB__OPC_SSE`: delegate to SSE prefix selection.
- `UD_TAB__OPC_3DNOW`: delegate to the 3DNow immediate-opcode path.

Within this chunk, the root table maps common one-byte opcodes and extension groups into entries that start with arithmetic, segment, system, SSE/MMX/3DNow, conditional move, setcc, bit operation, x87, stack, jump, string, and immediate arithmetic instruction forms.

## State And Invariants

- All chunk-local lookup arrays are `const`; there is no mutable state here.
- `ud_itab__0`, `ud_lookup_table_list`, and `ud_itab` are externally visible constant tables consumed by the udis86 decoder.
- Direct table values must remain valid indexes into the complete `ud_itab[]` array, including entries outside this chunk. The root table already references instruction indices as high as `1450`, while this chunk only contains entries through `0746`.
- `GROUP(n)` values must remain valid indexes into `ud_lookup_table_list[]`. This chunk defines and registers table indices through `1132`.
- Lookup-table array lengths are implicit. Correctness depends on matching each table's length to the indexing expression used for its type: 256 for opcode tables, 8 for `/reg` and `/rm`, 2 for `/mod` or `/m` where used, 3 for address/operand-size dispatches, 4 for SSE-prefix tables in many cases, and larger x87 tables for `modrm - 0xC0`.
- Zero entries are semantic invalid/missing decode targets, not null pointers. Since `ud_itab[0]` is `UD_Iinvalid`, zeros intentionally decode as invalid instruction entries.
- Prefix flags such as `P_aso`, `P_oso`, `P_rexw`, `P_rexr`, `P_rexx`, `P_rexb`, `P_inv64`, `P_def64`, `P_str`, and `P_seg` are bitmasks defined in `decode.h`. The decoder later interprets them for mode validity, default 64-bit behavior, prefix acceptance, operand sizing, segment semantics, and string-instruction handling.

## Dependencies

- `winsup.h` supplies platform/build basics and fixed-width integer availability for Cygwin.
- `decode.h` supplies the prefix flag macros, operand code and size enums, table and instruction-entry struct declarations, and extern declarations for the generated tables.
- `itab.h`, included by `decode.h`, supplies `enum ud_table_type` and `enum ud_mnemonic_code`.
- `decode.c` is the main consumer of `ud_itab__0`, `ud_lookup_table_list`, and `ud_itab`; it performs recursive table dispatch and operand construction.
- Operand codes and sizes used by the `O_*` shorthand macros are interpreted by `decode.c` operand decoding logic.
- `ud_mnemonics_str[]` is not in this chunk, but the mnemonic codes stored in `ud_itab[]` depend on that later generated string table for formatting elsewhere.

## Risks

- The source is generated by `udis86:scripts/ud_itab.py` and marked "do no edit"; hand edits risk drifting from the generator and breaking hidden index contracts.
- Table references are compact integer encodings. A single off-by-one in any `GROUP(n)` or direct instruction index can silently route an opcode to the wrong table or wrong instruction form.
- The `0x8000` group marker assumes lookup-table indexes stay below `0x8000`. Current indexes are far below that, but the encoding is a hard limit.
- Table lengths are not stored alongside arrays. If a table's type in `ud_lookup_table_list[]` does not match the array shape, decoder indexing can read past the intended initializer.
- The chunk boundary splits `ud_itab[]`, so validating direct instruction indexes or array closure requires later chunks.
- Some semantic distinctions are encoded only through prefix flags and operand-size macros, not through named code paths. Misclassifying a flag such as `P_inv64`, `P_def64`, or `P_rexw` changes decode validity or operand width.
- Vendor dispatch treats `UD_VENDOR_ANY` by selecting a valid slot based on zero/nonzero table entries. Tables using zero as `UD_Iinvalid` must preserve that convention.

## Unresolved Cross-Chunk References

- `ud_itab[]` continues after line 7045 with entries `0747` through the final instruction entry. Many lookup tables in this chunk reference those later indices.
- The closing brace and complete size of `ud_itab[]` are outside this chunk.
- `ud_mnemonics_str[]` begins later in the file and is outside this chunk; mnemonic display consistency cannot be checked here.
- Any generated footer, later macros, or compile-time declarations after line 7045 are outside this chunk.
- Decoder behavior is visible through `decode.c`, but this chunk does not include the implementation of `decode_insn()`, `decode_ext()`, `decode_ssepfx()`, or operand construction beyond the dependencies noted above.


### chunk_24b857ee6048_0002 lines 7046-8404

# Chunk Research: chunk_24b857ee6048_0002

Source path: `sources/newlib-cygwin/winsup/cygwin/udis86/itab.c`
Line range: 7046-8404

## Scope

This chunk is the tail of generated udis86 instruction metadata. It starts in the middle of the global instruction descriptor array `ud_itab[]`, covers descriptor indices `0747` through `1450`, closes that array at line 7750, then defines the non-Cygwin mnemonic string table `ud_mnemonics_str[]` under `#ifndef __INSIDE_CYGWIN__` through line 8404.

The file header outside this range says the file is generated by `udis86:scripts/ud_itab.py` and should not be edited manually. This chunk itself contains no functions and no executable logic beyond static data initializers and conditional compilation.

## APIs And Data Exports

- `ud_itab[]`: this chunk contributes the final contiguous entries of `const struct ud_itab_entry ud_itab[]`. Each row has a mnemonic enum, three operand descriptors, and a prefix/attribute mask. The declaration begins before this chunk; this chunk only contains the last rows and the closing brace.
- `ud_mnemonics_str[]`: this chunk defines `const char * ud_mnemonics_str[]` only when `__INSIDE_CYGWIN__` is not defined. The array maps `enum ud_mnemonic_code` values to printable mnemonic strings such as `"add"`, `"fadd"`, `"mov"`, `"syscall"`, SSE/SSE4 strings, and the final `"crc32"`.
- The table shapes come from `decode.h`: `struct ud_itab_entry` contains `enum ud_mnemonic_code mnemonic`, three `struct ud_itab_entry_operand` fields, and `uint32_t prefix`; `struct ud_itab_entry_operand` stores an operand code and operand size.
- Public users do not call anything in this chunk directly. Decoder code indexes `ud_itab[]`; non-Cygwin mnemonic lookup code indexes `ud_mnemonics_str[]`.

## Instruction Descriptor Coverage

The `ud_itab[]` segment in this chunk starts with arithmetic immediate/group rows:

- indices `0747`-`0768`: `adc`, `sbb`, `and`, `sub`, `xor`, `cmp`, and related immediate encodings over `O_Eb`, `O_Ev`, `O_Ib`, `O_sIb`, and `O_sIz`.
- indices `0769`-`0780`: `test`, `xchg`, `mov`, `lea`, segment moves, and `pop`.
- indices `0781`-`0849`: register-specialized `xchg`, sign/width conversion mnemonics, flag push/pop variants, accumulator memory moves, string moves/comparisons/stores/loads/scans, and register-immediate `mov`.
- indices `0850`-`0913`: rotate/shift encodings over immediate, implicit-one, and `CL` counts for byte and variable-width operands.
- indices `0914`-`0917`: `aam`, `aad`, `salc`, and `xlatb`.
- indices `0918`-`1394`: dense x87 floating-point descriptors, including memory float/int forms, `ST0`-`ST7` register forms, conditional moves, environment/control instructions, compare variants, pop variants, and status-word access.
- indices `1395`-`1418`: loop, jump-on-count, port I/O, call/jump immediate forms, prefix-like lock/rep rows, `hlt`, and `cmc`.
- indices `1419`-`1450`: group-style `test/not/neg/mul/imul/div/idiv`, flag control instructions, `inc/dec`, indirect call/jump, far jump/call, and push.

Operand and prefix symbols in this chunk are declarative dependencies interpreted elsewhere:

- operands include memory/register classes such as `O_Eb`, `O_Ev`, `O_Gb`, `O_Gv`, `O_M`, `O_Md`, `O_Mq`, `O_Mt`, x87 stack operands `O_ST0`-`O_ST7`, immediate operands `O_Ib`, `O_Iw`, `O_Iz`, `O_sIb`, `O_sIz`, branch operands `O_Jb`, `O_Jz`, and fixed registers such as `O_AL`, `O_AX`, `O_DX`, `O_eAX`, `O_rAX`.
- prefix masks include address/operand-size handling (`P_aso`, `P_oso`), REX bits (`P_rexw`, `P_rexr`, `P_rexx`, `P_rexb`), 64-bit mode validity/defaults (`P_inv64`, `P_def64`), string/segment handling (`P_str`, `P_strz`, `P_seg`), and `P_none`.

## Control Flow

There is no local control flow in the chunk. The runtime control flow is table-driven:

1. Decode logic walks opcode lookup tables generated earlier in `itab.c`.
2. A resolved table entry yields an integer index into `ud_itab[]`.
3. Decode code copies or references the selected `struct ud_itab_entry`, then interprets the operand descriptors and prefix flags to build the decoded instruction.
4. For non-Cygwin builds, public mnemonic lookup converts a `UD_I...` enum value to a string by indexing `ud_mnemonics_str[]`.

The visible chunk therefore affects control flow only by data selection. A wrong index, operand, or prefix flag changes decoded instruction semantics without any compiler warning.

## State And Invariants

- All state in this range is static read-only metadata after initialization.
- `ud_itab[]` indices must remain stable because upstream lookup tables store numeric indices, not pointers to the rows shown here.
- `ud_mnemonics_str[]` order must exactly match `enum ud_mnemonic_code` order from `itab.h`. The first entries `"invalid"`, `"3dnow"`, `"none"`, `"db"`, and `"pause"` show that this is enum-order data, not alphabetic data.
- The `ud_itab[]` row comments are generated index comments. They are not used by C, but they are important audit hints for verifying alignment with lookup-table references.
- Cygwin-internal builds compile out `ud_mnemonics_str[]`; non-Cygwin builds expose it and depend on it through the mnemonic lookup API.

## Dependencies

- `winsup.h` and `decode.h` are included before this chunk. `decode.h` provides the struct definitions, operand/prefix constants, and extern declarations for `ud_itab[]` and `ud_lookup_table_list[]`.
- `itab.h`, included by `decode.h`, defines `enum ud_mnemonic_code`, `enum ud_table_type`, operand aliases used in generated rows, and the `ud_mnemonics_str[]` extern for non-Cygwin users.
- Earlier generated lookup tables in this same source file reference `ud_itab[]` rows by numeric index. The rows in this chunk include targets for opcode/mod/reg/x87 table entries defined outside the chunk.
- `decode.c` indexes `ud_itab[]` during decode, including setting `u->itab_entry = &ud_itab[ptr]` and assigning `u->mnemonic = ud_itab[ptr].mnemonic`.
- `udis86.c` implements non-Cygwin mnemonic lookup by returning `ud_mnemonics_str[c]`.

## Risks

- Manual edits are high risk because this is generated, index-sensitive metadata. Adding, removing, or reordering any `ud_itab[]` row will desynchronize earlier lookup-table indices.
- Mnemonic string order is equally fragile. Any missing or extra string shifts every later `enum ud_mnemonic_code` mapping and makes disassembly output wrong.
- The chunk begins mid-array at `ud_itab[]` index `0747`; validating this chunk in isolation cannot prove that the preceding row count, opening declaration, or lookup references are correct.
- Several descriptors encode architecture-mode behavior with compact prefix masks. Small differences such as `P_inv64` versus `P_def64`, or missing `P_oso`/`P_rexw`, can silently change 16/32/64-bit decoding.
- x87 rows are dense and repetitive. Copy/paste or generator defects in the `ST0`-`ST7` blocks would be hard to detect by visual inspection alone.
- The `__INSIDE_CYGWIN__` guard means builds inside and outside Cygwin expose different symbols. Code that assumes `ud_mnemonics_str[]` exists must stay outside the internal Cygwin configuration.

## Unresolved Cross-Chunk References

- The declaration start for `ud_itab[]` and rows `0000`-`0746` are in an earlier chunk. This chunk cannot confirm total row count alignment before index `0747`.
- The lookup-table list and individual `ud_itab__N` dispatch arrays that point at indices `0747`-`1450` are outside this range, mostly earlier in `itab.c`.
- The generated operand alias macros or enum values such as `O_Ev`, `O_sIz`, `O_ST0`, and `UD_I...` are defined outside this chunk through `itab.h`/`decode.h`.
- The decode-time consumers in `decode.c` and public lookup consumer in `udis86.c` are outside this file chunk, so the exact validation paths and error handling are inferred from symbol references rather than visible here.
- The generator script `udis86:scripts/ud_itab.py` is outside this chunk. Any authoritative change should be made through that generator or its source instruction database, not directly in this generated C file.

