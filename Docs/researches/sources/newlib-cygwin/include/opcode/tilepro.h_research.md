# Research: sources/newlib-cygwin/include/opcode/tilepro.h

## Purpose

`tilepro.h` defines the TILEPro opcode interface. Like the TILE-Gx header, it provides mnemonic enums, 64-bit bundle field helpers, operand/opcode descriptors, decoder entry points, and register/SPR metadata. It also includes TILEPro static-network instruction support guarded by `DISASM_ONLY` and non-kernel/non-libc conditionals.

## Important APIs and Data Structures

- `tilepro_bundle_bits` is the 64-bit bundle representation.
- `tilepro_mnemonic` enumerates TILEPro bundle mnemonics, including many `_SN` variants and ending with `TILEPRO_OPC_NONE`.
- `TILEPRO_BPT_BUNDLE` gives the fixed `{ bpt ; nop }` bundle.
- Static-network support defines `TILEPRO_SN_MAX_OPERANDS`, `tilepro_sn_mnemonic`, route encode/decode tables, direction names, and destination maps when `DISASM_ONLY` is not set.
- Inline `get_*` and `create_*` helpers cover normal bundle fields and static-network fields: opcodes, registers, immediates, branch/jump offsets, mode bits, mask boundaries, route fields, and shift/unary extensions.
- `tilepro_pipeline`, `tilepro_is_x_pipeline(p)`, and `tilepro_operand_type` model pipeline and operand classes.
- Bundle constants define instruction count, pipeline count, bundle size/alignment, static-network instruction size, register count, and static-network register count.
- `struct tilepro_operand`, `tilepro_operands[]`, `tilepro_bundle_decoder_fsms`, and `struct tilepro_opcode` describe operand encodings and opcode metadata.
- `struct tilepro_sn_opcode` and `tilepro_sn_opcodes[]` describe 16-bit static-network opcodes in non-kernel/non-libc builds.
- `struct tilepro_decoded_instruction`, `parse_insn_tilepro(...)`, and `find_opcode(...)` provide structured decoding and per-pipeline opcode lookup.
- Register and SPR APIs include `tilepro_register_names[]`, `struct tilepro_spr`, `tilepro_sprs[]`, `tilepro_num_sprs`, and `get_tilepro_spr_name(...)`.

## Control Flow

Bundle decoding inspects `TILEPRO_BUNDLE_Y_ENCODING_MASK` to distinguish X and Y encodings, then uses the per-pipeline decoder FSMs to identify instructions in the appropriate pipelines. Matched opcodes carry operand indices into `tilepro_operands`, whose extract callbacks decode operand values. Static-network instructions use separate 16-bit opcode descriptors and route mapping tables. Assembly construction follows the inverse path by ORing fixed opcode bits with operand insert results from the inline `create_*` helpers.

## Dependencies

The header is declaration-oriented and depends on implementation files for opcode arrays, operand arrays, decoder FSMs, static-network tables, register names, and SPR lists. Conditional compilation changes availability of static-network and disassembler metadata: `DISASM_ONLY` affects some static-network encode/decode declarations, while `__KERNEL__` and `_LIBC` omit fixed mask/value arrays and some naming tables. Generic `tile_` aliases at the end support shared TILE code.

## Integration Points

Disassemblers use `parse_insn_tilepro`, `find_opcode`, opcode descriptors, register names, and SPR names for textual and structured output. Assemblers and relocation handling use operand descriptors for range checking, signedness, PC-relative handling, right shifts, and default relocations. Static-network route encode/decode tables integrate network-instruction syntax with compact 16-bit encodings.

## Risks

- Conditional compilation creates multiple API surfaces; code that assumes static-network or fixed-bit metadata exists may fail in reduced configurations.
- Several field helpers assemble discontinuous bitfields, especially jump offsets and `SrcA_Y2`; tests must catch high-bit placement errors.
- `TILEPRO_MAX_OPERANDS` and `TILEPRO_SN_MAX_OPERANDS` differ, so normal and static-network instruction paths cannot share operand-array assumptions blindly.
- The generic `tile_` aliases can conflict if TILEPro and TILE-Gx headers are included together.
- Static-network route tables encode multidimensional state in flat arrays, making incorrect indices hard to diagnose from type checking alone.

## Test and Build Signals

Build signals include clean compilation with and without `DISASM_ONLY`, and in normal versus kernel/libc-style configurations. Behavioral tests should decode known X and Y bundles, validate the `{ bpt ; nop }` constant, exercise static-network opcodes and route tables, test `find_opcode` for each pipeline, verify jump and branch offset sign/placement, and round-trip inline `get_*`/`create_*` helpers for discontinuous fields.
