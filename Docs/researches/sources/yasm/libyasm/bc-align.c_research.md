# Research: sources/yasm/libyasm/bc-align.c

## Purpose
`bc-align.c` implements alignment bytecode. It calculates how many bytes are needed to advance to an alignment boundary and emits explicit fill bytes, architecture-provided code-fill patterns, or zeros.

## Important APIs/Data Structures
The private `bytecode_align` stores `boundary`, optional `fill`, optional `maxskip`, and optional `code_fill`. The file defines a `yasm_bytecode_callback` named `bc_align_callback` with destroy, print, finalize, calc_len, expand, and tobytes handlers. The public constructor is `yasm_bc_create_align(...)`.

## Control Flow
Finalize verifies that boundary/fill/maxskip expressions are constant. Length calculation delegates to `bc_align_expand`, which computes the next aligned offset, sets bytecode length, and honors `maxskip` by reducing length to zero when the skip is too large. Byte output recomputes length, checks `maxskip`, then fills the output buffer with a constant byte, code-fill sequences up to the largest available length, or zero bytes.

## Dependencies
It depends on `util.h`, `libyasm-stdint.h`, `coretype.h`, `errwarn.h`, `intnum.h`, `expr.h`, and `bytecode.h`.

## Integration Points
Parsers or directives create this bytecode for alignment directives. The bytecode framework calls its callbacks during finalize, span/length calculation, and object output. Architecture modules provide `code_fill` patterns such as multi-byte NOPs.

## Risks
The boundary calculation uses bit masking, which only works correctly for power-of-two boundaries; non-power-of-two constants are not rejected here. `bc_align_print` calls `yasm_expr_print` on nullable fill/maxskip without local NULL guards. Code-fill output fails if no suitable fill length exists.

## Test/Build Signals
Tests should cover boundary zero, power-of-two boundaries, non-power-of-two behavior, explicit fill, code fill, no fill, `maxskip` suppressing output, constant-expression validation errors, and object bytes at offsets around boundary transitions.
