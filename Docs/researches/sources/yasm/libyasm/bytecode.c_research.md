# Research: sources/yasm/libyasm/bytecode.c

## Purpose

`bytecode.c` implements the generic lifecycle and utility operations for all YASM bytecodes. It owns common fields such as repetitions, offsets, lengths, attached symbols, and callback dispatch into specific bytecode implementations.

## Important APIs and Data Structures

- `yasm_bc_create_common()` allocates and initializes a `yasm_bytecode`.
- `yasm_bc_transform()` replaces a bytecode's callback and contents after destroying old contents.
- `yasm_bc_set_multiple()`, `yasm_bc_get_multiple()`, and `yasm_bc_get_multiple_expr()` manage repeat counts.
- `yasm_bc_finalize()`, `yasm_bc_calc_len()`, `yasm_bc_expand()`, and `yasm_bc_tobytes()` implement the main lifecycle dispatch.
- `yasm_bc__add_symrec()` tracks symbols associated with a bytecode.
- `yasm_calc_bc_dist()` and `yasm_bc_next_offset()` provide post-optimization distance/offset helpers.
- Common callback stubs (`yasm_bc_finalize_common()`, `yasm_bc_calc_len_common()`, `yasm_bc_expand_common()`, `yasm_bc_tobytes_common()`) are reusable by bytecode types with no behavior in a phase.

## Control Flow

A bytecode is created with optional callback/contents and default offset `~0UL`. Finalization first calls the type-specific finalizer, then finalizes the generic `multiple` expression and requires it to be absolute. Length calculation resets `bc->len`, calls the type-specific `calc_len`, then resolves `multiple`; non-constant multiples become span dependencies with span ID `0`, while constant negative multiples produce errors. Span expansion with ID `0` updates `bc->mult_int`; other span IDs dispatch to the bytecode-specific expand callback. Output resolves the final multiple, special-cases reserve bytecodes as gaps, allocates a larger buffer if needed, calls the type-specific `tobytes` once per repetition, and checks that each call writes exactly `bc->len` bytes.

## Dependencies

This file depends on `coretype.h`, `errwarn.h`, `intnum.h`, `expr.h`, `value.h`, `symrec.h`, and `bytecode.h`. It uses the YASM allocator hooks, expression finalization/int extraction, diagnostic reporting, and bytecode callback definitions.

## Integration Points

All concrete bytecode implementations, including `bc-incbin.c`, `bc-org.c`, and `bc-reserve.c`, integrate through this file's callback dispatch. Section layout code relies on `offset`, `len`, `mult_int`, and special bytecode classifications. Symbol code calls `yasm_bc__add_symrec()`. Object formats receive byte buffers and relocation/value callbacks through `yasm_bc_tobytes()`.

## Risks

`yasm_bc__add_symrec()` uses a simple reallocating NULL-terminated array, which is intentionally inefficient for many labels. Multiplication of `bc->len * bc->mult_int` is not guarded against overflow. `yasm_bc_tobytes()` allocates `mybuf` but does not free it if a later callback reports an error; callers must handle returned buffers correctly. Empty bytecodes trigger internal errors in most lifecycle phases. Non-constant multiples depend on span resolution and can leave `mult_int` at zero during early layout.

## Test and Build Signals

Signals include tests for `TIMES` and reserve behavior (`times0`, `timesfwd`, `times-res`, over/underflow error tests), bytecode length mismatch internal checks, multiple expression diagnostics, symbol distance calculations after optimization, and reserve gap output. Build signals are successful linkage of all concrete bytecode callback tables against the prototypes in `bytecode.h`.
