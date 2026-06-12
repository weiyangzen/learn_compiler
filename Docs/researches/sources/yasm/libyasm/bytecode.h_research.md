# Research: sources/yasm/libyasm/bytecode.h

## Purpose

`bytecode.h` defines the core bytecode interface used by libyasm to represent parsed assembly output before final object emission. It declares the callback contract for bytecode implementations, the `yasm_bytecode` structure, constructors for concrete bytecode classes, lifecycle APIs, and data-value list APIs.

## Important APIs and Data Structures

- `yasm_dataval` and `yasm_datavalhead` represent data directive values and their STAILQ list.
- `yasm_bc_add_span_func` is the callback used during layout to register span-dependent bytecodes.
- `yasm_bytecode_callback` defines per-type operations: `destroy`, `print`, `finalize`, `elem_size`, `calc_len`, `expand`, `tobytes`, and `special`.
- `enum yasm_bytecode_special_type` identifies ordinary bytecodes, reserves, offset adjusters, and instruction bytecodes.
- `struct yasm_bytecode` contains list linkage, callback, section pointer, repeat expression, length, integer multiple, line, offset, optimization index, attached symbols, and type-specific contents.
- Public APIs include `yasm_bc_create_common()`, `yasm_bc_transform()`, `yasm_bc_finalize()`, `yasm_bc_calc_len()`, `yasm_bc_expand()`, `yasm_bc_tobytes()`, and constructors for data, LEB128, reserve, incbin, align, and org bytecodes.

## Control Flow

Concrete bytecode files define a `yasm_bytecode_callback` and construct bytecodes through `yasm_bc_create_common()`. After parsing, higher layers call `yasm_bc_finalize()` for expression cleanup, then `yasm_bc_calc_len()` to produce minimal lengths and register spans, then repeatedly call `yasm_bc_expand()` as span values change, and finally call `yasm_bc_tobytes()` to materialize bytes or gaps. Data-value APIs provide a parallel list lifecycle for data bytecodes.

## Dependencies

The header depends on core YASM types from `coretype.h`, queue macros from `compat-queue.h` via the broader include path, file/stdio declarations, and expression/value/symbol/object-format types. It also depends on byte-writing and relocation/value callback definitions declared in `coretype.h`.

## Integration Points

This is the contract shared by parser/directive code, section layout, optimization, instruction encoding, object-format output, and debug/list printing. `bc-incbin.c`, `bc-org.c`, and `bc-reserve.c` implement examples of the callback model. Object formats provide `yasm_output_value_func` and optional relocation output callbacks consumed by `tobytes`.

## Risks

The callback contract is strict: `calc_len` must add to `bc->len`, `expand` must update lengths consistently, and `tobytes` must advance the buffer by exactly `bc->len`. The `multiple` expression is intentionally excluded from base `len`, so higher layers must multiply with `mult_int` at the correct stage. `special` flags change output semantics, especially reserves and offset bytecodes. The `symrecs` field is a raw NULL-terminated array with manual ownership.

## Test and Build Signals

Build signals include every bytecode implementation compiling against the callback signature and every caller using the correct ownership annotations. Test signals include successful data/reserve/incbin/align/org/instruction layout, span expansion convergence, byte-output size verification, correct gap handling, and correct diagnostics for invalid multiples or unresolved expressions.
