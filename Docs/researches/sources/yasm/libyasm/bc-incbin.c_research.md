# Research: sources/yasm/libyasm/bc-incbin.c

## Purpose

`bc-incbin.c` implements the bytecode type behind YASM's `incbin` directive. It models "include raw bytes from an external file" as a `yasm_bytecode` whose length is derived from the referenced file, an optional start offset, and an optional maximum byte count.

## Important APIs and Data Structures

- `bytecode_incbin` stores the owned `filename`, the source file name that contained the directive (`from`), and owned optional `yasm_expr` values for `start` and `maxlen`.
- `yasm_bc_create_incbin()` is the public constructor declared in `bytecode.h`.
- `bc_incbin_callback` wires the implementation into the generic bytecode engine with destroy, print, finalize, calc_len, expand, and tobytes callbacks.
- `bc_incbin_finalize()` finalizes `start` and `maxlen` through `yasm_value_finalize_expr()`, requiring absolute expressions.
- `bc_incbin_calc_len()` resolves constant offsets/counts, opens the include file, determines file length, and adds the selected byte count to `bc->len`.
- `bc_incbin_tobytes()` opens and seeks the file again, then copies exactly `bc->len` bytes into the output buffer.

## Control Flow

Creation records line-map context with `yasm_linemap_lookup()` so relative include lookup can use the file that contained the directive. During bytecode finalization, expressions are simplified relative to the previous bytecode and rejected if too complex or relocatable. During length calculation, the finalized expressions must reduce to integer constants; non-constant `incbin` offsets and lengths are explicitly unsupported. The file is opened via YASM include-file lookup, its size is measured with `fseek()`/`ftell()`, the start offset is clamped to EOF with a warning, and the resulting byte count is added to the bytecode length. During output, the file is reopened, seeked to the resolved start, read into the current output pointer, and the pointer is advanced by the optimized length.

## Dependencies

This file depends on `coretype.h` for core opaque types and allocation hooks, `linemap.h` for source-file lookup, `errwarn.h` for diagnostics, `intnum.h`/`expr.h`/`value.h` for expression finalization and integer extraction, `bytecode.h` for the callback contract, and `file.h` for `yasm_fopen_include()`.

## Integration Points

`bc-incbin.c` plugs into the generic `yasm_bc_*` lifecycle from `bytecode.c`: creation, finalization, length optimization, and byte emission. It also integrates with parser/directive code through the `yasm_bc_create_incbin()` API and with include-path handling through `yasm_fopen_include()`. Object-format output sees this as ordinary bytes once `bc_incbin_tobytes()` has filled the buffer.

## Risks

The implementation stores lengths and offsets as `unsigned long`, so very large files can exceed what `ftell()` and the cast can safely represent. Error paths after failed `fseek()` in length calculation do not close the file before returning. `start` and `maxlen` must be constant by calculation time; valid-looking symbolic expressions currently fail with a "not implemented" error. `bc_incbin_tobytes()` trusts the previously calculated `bc->len`, so file contents changing between length calculation and output can produce read failures or mismatched output.

## Test and Build Signals

Relevant test signals include `sources/yasm/libyasm/tests/incbin.asm` and `incbin.hex`, plus cases for missing files, start past EOF warnings, partial reads with `start` and `maxlen`, and non-constant expressions. Build signals are successful compilation with file/include support and no callback length mismatch from `yasm_bc_tobytes()`.
