# Research: sources/newlib-cygwin/include/opcode/tilegx.h

## Purpose

`tilegx.h` defines the TILE-Gx opcode interface, including mnemonic enums, bundle bit manipulation helpers, operand and opcode descriptors, bundle decoding metadata, and register/SPR name interfaces. It supports machine-readable disassembly of 64-bit TILE-Gx instruction bundles with X and Y pipeline encodings.

## Important APIs and Data Structures

- `tilegx_bundle_bits` is the 64-bit bundle representation.
- `tilegx_mnemonic` enumerates all TILE-Gx instruction mnemonics, ending with `TILEGX_OPC_NONE`.
- `TILEGX_BPT_BUNDLE` provides the fixed bundle encoding for `{ bpt ; nop }`.
- Inline `get_*` and `create_*` helpers extract and construct fields such as opcodes, register operands, immediates, branch offsets, jump offsets, shift amounts, bitfield starts/ends, and mode bits.
- `sign_extend(int n, int num_bits)` provides local signed extension for extracted immediates.
- `tilegx_pipeline` names the five pipeline encodings: `X0`, `X1`, `Y0`, `Y1`, and `Y2`; `tilegx_is_x_pipeline(p)` classifies X pipelines.
- `tilegx_operand_type` distinguishes register, immediate, address, and SPR operands.
- Bundle constants define instruction count, pipeline count, bundle size/alignment, and register count.
- `struct tilegx_operand` describes operand type, default relocation, range metadata, source/destination flags, PC-relative status, right shift, and insert/extract callbacks.
- `tilegx_operands[]`, `tilegx_bundle_decoder_fsms`, and `struct tilegx_opcode` provide operand descriptors, per-pipeline decoder FSMs, and opcode metadata.
- `struct tilegx_decoded_instruction` and `parse_insn_tilegx(...)` expose non-textual bundle decoding.
- Non-kernel/non-libc builds also expose register names, SPR descriptors, `tilegx_sprs[]`, `tilegx_num_sprs`, and `get_tilegx_spr_name(...)`.

## Control Flow

Disassembly or machine decoding treats each 64-bit bundle as `tilegx_bundle_bits`, determines the bundle mode from `TILEGX_BUNDLE_MODE_MASK`, and decodes each occupied pipeline using `tilegx_bundle_decoder_fsms`. For a matched `tilegx_opcode`, operand indices select `tilegx_operand` descriptors whose `extract` functions recover operand values. Assembly-like construction uses opcode fixed bits plus each operand's `insert` callback and the inline `create_*` field helpers.

## Dependencies

The header is self-contained for declarations and inline bit helpers, but it depends on implementation files for `tilegx_operands`, `tilegx_opcodes`, decoder FSM tables, register names, and SPR tables. It conditionally excludes disassembler-only metadata in `__KERNEL__` or `_LIBC` builds. At the bottom it aliases TILE-Gx types and constants to generic `tile_` names for code shared with other TILE architectures.

## Integration Points

The binutils disassembler can use `parse_insn_tilegx` for structured decoding or `tilegx_opcodes` and register names for text output. Assemblers and relocation logic use operand metadata such as `default_reloc`, signedness, PC-relative status, and right shifts. Shared TILE code can include this header and use `tile_bundle_bits`, `TILE_BUNDLE_SIZE_IN_BYTES`, and alignment aliases without hard-coding the TILE-Gx prefix.

## Risks

- Bit extraction helpers mix 32-bit casts and 64-bit shifts; field helpers must preserve high-half fields by casting before shifting.
- `struct tilegx_opcode` contains fixed mask/value arrays only outside kernel/libc builds, so code must respect the conditional layout.
- Decoder correctness relies on generated FSM tables matching the opcode descriptors and inline field helpers.
- Operand arrays are sized by `TILEGX_MAX_OPERANDS`, which is four because of `bfexts`; adding wider-arity instructions requires updating this limit.
- The generic `tile_` aliases can collide if multiple TILE architecture headers are included in one translation unit.

## Test and Build Signals

Build signals include clean compilation in normal, `__KERNEL__`, and `_LIBC` configurations, especially around conditional struct fields. Behavioral tests should parse known X and Y bundles, validate `{ bpt ; nop }`, check branch and jump offsets with PC-relative operands, exercise all five pipeline encodings, verify SPR name lookup, and round-trip field helper extraction and construction for high-bit bundle fields.
