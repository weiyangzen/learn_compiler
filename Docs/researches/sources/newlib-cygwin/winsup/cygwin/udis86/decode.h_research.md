# Research: sources/newlib-cygwin/winsup/cygwin/udis86/decode.h

## Purpose

`decode.h` defines the internal instruction-table contract used by the udis86 decoder. It provides instruction length limits, table prefix-bit encodings, operand code and operand size enums, helpers for complex memory/register operand sizes, instruction-table entry structures, lookup-table list entries, and extern declarations for the generated/static decode tables.

## Important APIs and Data Structures

- `MAX_INSN_LENGTH` fixes the maximum decoded x86 instruction length at 15 bytes.
- Prefix-bit macros such as `P_cast`, `P_rexb`, `P_inv64`, `P_rexw`, `P_def64`, `P_rexr`, `P_oso`, `P_aso`, `P_rexx`, `P_ImpAddr`, `P_seg`, `P_str`, and `P_strz` encode properties on `struct ud_itab_entry.prefix`. The paired `P_*()` accessors extract those bits.
- `enum ud_operand_code` defines the compact operand descriptors stored in the instruction table. Codes cover ModR/M operands (`OP_E`, `OP_G`, `OP_M`, `OP_R`), immediates (`OP_I`, `OP_sI`, `OP_J`), fixed registers (`OP_AL`, `OP_AX`, `OP_R0` through `OP_R7`), segment registers, FPU stack registers, SIMD/MMX operands, control/debug registers, and internal memory/register mixed forms (`OP_MR`, `OP_MU`).
- `enum ud_operand_size` defines symbolic and concrete operand sizes. `SZ_V`, `SZ_Z`, `SZ_Y`, and `SZ_RDQ` are resolved at decode time; `SZ_B`, `SZ_W`, `SZ_D`, `SZ_Q`, `SZ_T`, and `SZ_O` are concrete bit sizes; the `SZ_*` values above 255 encode split memory/register sizes.
- `Mx_mem_size` and `Mx_reg_size` extract the memory and register portions of the complex mixed-size encodings.
- `struct ud_itab_entry_operand` pairs an operand code with an operand size.
- `struct ud_itab_entry` stores a mnemonic, up to three operand descriptors, and prefix metadata for one concrete instruction.
- `struct ud_lookup_table_list_entry` stores an opcode lookup table pointer, table type, and metadata string.
- `ud_opcode_field_sext(uint8_t primary_opcode)` is a small helper that reports whether bit 1 of the primary opcode is set, used as an opcode-derived sign-extension signal by decoder/translator logic.

## Control Flow

This header does not execute decode flow directly, but it shapes the flow in `decode.c`. The decoder reads opcode bytes, follows `ud_lookup_table_list` entries by table type, lands on a `ud_itab_entry`, then uses the entry's operand descriptors to call the correct operand decoder. Prefix bits are consulted after opcode selection to reject invalid 64-bit instructions, mask relevant REX bits, choose default 64-bit operand size, decide whether prefixes are operand/address overrides, and determine whether segment or string prefixes are semantically retained.

Complex mixed-size operand values are resolved when the decoder sees an operand that may be either register or memory: the ModR/M mode decides whether `Mx_reg_size` or `Mx_mem_size` is used.

## Dependencies

- Includes `types.h` for fixed-width and project attribute definitions.
- Includes `itab.h` for mnemonic and lookup-table type enums such as `enum ud_mnemonic_code` and `enum ud_table_type`.
- Declares but does not define `ud_itab[]` and `ud_lookup_table_list[]`; those definitions must be supplied by the udis86 table-generation/build outputs or companion source files.

## Integration Points

- `decode.c` is the primary consumer of this header. It relies on the prefix bits, operand codes, operand sizes, table entry structures, and table externs.
- Public-facing code indirectly depends on these definitions because decoded `struct ud` results originate from `ud_itab_entry` metadata.
- Any generator or maintainer of the udis86 instruction tables must produce data matching this exact ABI: enum numeric order, concrete size values, complex size encoding, and high-bit table-pointer convention used by the decoder.

## Risks

- The comment notes that operand-code order is important, and several concrete operand-size values are hard-coded. Reordering enum values or changing fixed sizes would break decoder assumptions and table compatibility.
- Prefix-bit layout is part of the instruction-table ABI. Adding or moving bits without updating `decode.c` and table generation can silently alter decode semantics.
- Complex size encodings place memory size in the high byte and register size in the low byte. Values outside that encoding scheme would make `Mx_mem_size` and `Mx_reg_size` return incorrect sizes.
- The lookup-table list stores raw `uint16_t` table pointers/indices that `decode.c` interprets with the high bit as an indirection marker. Table sizes and indices must stay within that convention.

## Test/Build Signals

- Compile-time signals include successful inclusion by `decode.c` and successful linkage against definitions of `ud_itab` and `ud_lookup_table_list`.
- Table-generation tests should verify enum stability, prefix-bit compatibility, complex operand-size encoding, and that every emitted operand code/size pair is supported by `decode.c`.
- Runtime decoder tests that exercise each operand code family provide coverage for this header's table contract.
