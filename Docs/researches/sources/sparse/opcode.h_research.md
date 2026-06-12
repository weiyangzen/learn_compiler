# Research: sources/sparse/opcode.h

## Purpose
`opcode.h` turns `opcode.def` into the public opcode enum and declares the opcode metadata table used by IR analysis, optimization, and checker code.

## Important APIs/Data Structures
- `enum opcode` is generated from `opcode.def`, with `OP_LAST` kept as the sentinel.
- `struct opcode_table` stores transform metadata: `negate`, `swap`, `sign`, `to_float`, `arity`, and `flags`.
- Flag constants define opcode categories and properties: target-producing, commutative, associative, unary, binary, compare, signed, and unsigned.
- Inline helpers `opcode_negate()`, `opcode_swap()`, and `opcode_float()` read metadata from `opcode_table`.

## Control Flow
The header performs compile-time expansion of `opcode.def` using temporary `OPCODE` and `OPCODE_RANGE` macro definitions. At runtime the inline helpers index `opcode_table`; `opcode_float()` returns the original opcode unless the provided type is a float type.

## Dependencies
- Includes `symbol.h` for `struct symbol` and `is_float_type()`.
- Depends on a separately defined `opcode_table[]` matching the generated enum order.
- Depends on `opcode.def` preserving X-macro contract and opcode ordering.

## Integration Points
- Used by IR instruction definitions and passes that classify or transform opcodes.
- `scheck.c` depends on generated range aliases like `OP_BINARY` and `OP_BINCMP`.
- Optimizers can use `opcode_negate()` and `opcode_swap()` to canonicalize comparisons.

## Risks
- There is no bounds check on `opcode_table[opcode]`; invalid opcodes will index arbitrary metadata.
- Bitfield widths constrain metadata values; adding flags or arities may require layout changes.
- `opcode_float()` can return `OP_BADOP` if `opcode.def` has no floating mapping, so callers must be prepared for unsupported conversions.

## Test/Build Signals
- Compile-time X-macro expansion catches syntax errors in `opcode.def`.
- Useful validation includes building all IR users and running tests that exercise compare negation, operand swapping, signedness conversion, and float opcode conversion.
