# Research: sources/yasm/libyasm/bc-data.c

## Purpose
`bc-data.c` implements data and LEB128 bytecode. It converts parsed data values, strings/raw bytes, reserve directives, repeat counts, and LEB128 values into output byte sequences.

## Important APIs/Data Structures
`struct yasm_dataval` is an STAILQ node with type `DV_EMPTY`, `DV_VALUE`, `DV_RAW`, `DV_ULEB128`, `DV_SLEB128`, or `DV_RESERVE`, plus value/raw union data and optional `multiple` expression. `bytecode_data` owns a `yasm_datavalhead` and item size. Public constructors/helpers include `yasm_bc_create_data`, `yasm_bc_create_leb128`, `yasm_dv_create_expr`, `yasm_dv_create_raw`, `yasm_dv_create_reserve`, `yasm_dv_get_value`, `yasm_dv_set_multiple`, `yasm_dv_get_multiple`, `yasm_dvs_delete`, `yasm_dvs_append`, and `yasm_dvs_print`.

## Control Flow
Finalize resolves values and repeat expressions relative to previous bytecode, requires LEB128 constants, and warns for negative unsigned LEB128. Length calculation sums each dataval's byte length multiplied by repeat count. Output emits relocatable values through `output_value`, raw bytes through `memcpy`, LEB128 bytes through `yasm_intnum_get_leb128`, and reserve bytes as zeros. `yasm_bc_create_data` first prescans input datavals to coalesce constants/raw/reserves into raw byte buffers, then performs a second pass to copy or transfer values and delete input nodes.

## Dependencies
It depends on `util.h`, `libyasm-stdint.h`, `coretype.h`, `errwarn.h`, `intnum.h`, `expr.h`, `value.h`, `bytecode.h`, and `arch.h` for endian-aware integer serialization.

## Integration Points
Parser data directives ultimately create datavals and data bytecode. Object output uses the bytecode callback to emit bytes and relocations. Architecture modules participate when integer constants larger than one byte need endian-specific conversion.

## Risks
In `bc_data_tobytes`, the `DV_ULEB128`/`DV_SLEB128` case lacks an explicit `break`, so execution falls through to `DV_RESERVE` and may emit additional zero bytes based on `dv->data.val.size`; this is either intentional coupling or a defect requiring tests. `size == 0` paths for LEB128 must avoid raw-string rounding divisions in generic data paths. Repeat-count expressions must become absolute nonnegative constants or output is skipped with errors.

## Test/Build Signals
Tests should cover numeric constants, relocatable values, raw strings padded to item size, reserve bytes, repeat counts including zero/negative/nonconstant, unsigned and signed LEB128, negative ULEB128 warnings, endian conversion via an architecture, and the potential LEB128 fallthrough behavior.
