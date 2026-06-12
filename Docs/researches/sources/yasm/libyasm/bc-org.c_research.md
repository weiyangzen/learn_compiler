# Research: sources/yasm/libyasm/bc-org.c

## Purpose

`bc-org.c` implements the bytecode type for `ORG`-style fixed section offsets. It emits fill bytes until the current bytecode offset reaches a requested section offset and reports an error if existing data has already passed that target.

## Important APIs and Data Structures

- `bytecode_org` stores the target section offset (`start`) and byte fill value (`fill`).
- `yasm_bc_create_org()` constructs a `yasm_bytecode` with the ORG callback table.
- `bc_org_callback` marks the bytecode as `YASM_BC_SPECIAL_OFFSET`, which tells higher layers this bytecode adjusts position rather than representing ordinary data.
- `bc_org_calc_len()` delegates to `bc_org_expand()` using the current bytecode offset.
- `bc_org_expand()` checks overlap and sets `bc->len` to the gap between `new_val` and `start`.
- `bc_org_tobytes()` writes the fill value for the computed gap.

## Control Flow

Creation stores the fixed target and fill value. Finalization is a no-op because `ORG` here already receives concrete unsigned long inputs. Length calculation calls the expand path with `new_val` set to `bc->offset`; this path rejects offsets greater than the target and otherwise computes the padding length. Output repeats `YASM_WRITE_8(*bufp, org->fill)` for the gap from `bc->offset` to `org->start`, relying on `YASM_WRITE_8` to advance the buffer pointer.

## Dependencies

The file includes the YASM core, file utilities, diagnostics, integer/expression/value headers, and `bytecode.h`. Although the expression headers are not directly exercised by this implementation, they are part of the common bytecode source include pattern.

## Integration Points

This bytecode participates in the same optimization/output loop as other bytecodes through `yasm_bc_calc_len()`, `yasm_bc_expand()`, and `yasm_bc_tobytes()`. The special type `YASM_BC_SPECIAL_OFFSET` is the key integration flag for section layout logic that must distinguish offset-setting bytecodes from bytecodes that simply add data.

## Risks

`fill` is stored as `unsigned long` but only the low 8 bits are written; the source contains a note that wider fill handling is not implemented. Overlap checks depend on correct `bc->offset` calculation before length/output phases. The expand callback ignores `span`, `old_val`, and threshold outputs, so it is specialized for offset recomputation rather than general span expansion. Casting offsets through `long` in `bc_org_calc_len()` can be problematic on targets where section offsets exceed signed long range.

## Test and Build Signals

Useful signals include assembly tests that place `ORG` before and after emitted data, verify generated fill bytes, and assert an "ORG overlap with already existing data" diagnostic on overruns. Build signals are callback compatibility with `bytecode.h` and byte-output length checks in `yasm_bc_tobytes()`.
