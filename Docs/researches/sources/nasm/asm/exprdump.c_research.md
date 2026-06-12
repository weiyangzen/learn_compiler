# Research: sources/nasm/asm/exprdump.c

## Purpose
`exprdump.c` is a small debugging utility for printing NASM expression vectors to standard output in a readable internal form.

## Important APIs/Data Structures
- `dump_expr(const expr *e)` prints an entire expression vector.
- `expr_type(int32_t type)` maps expression term type codes to names such as `unknown`, `simple`, `wrt`, `sae`, register names, or segment-base descriptions.
- It uses `expr` vector terms with `type` and `value`, terminated by `type == 0`.

## Control Flow
`dump_expr()` prints an opening bracket, iterates each non-terminating expression term, formats `<type-name(type-code),value>`, and ends with a closing bracket. `expr_type()` handles known expression sentinels first, then register ranges, then segment-base terms, and finally reports `ERR` for unknown type codes.

## Dependencies
The file includes `nasm.h` for expression constants, register-name tables, `location.segment`, and integer formatting macros. It prints directly with `printf()`.

## Integration Points
This utility is intended for debugging expression vectors produced by `eval.c` and interpreted by `exprlib.c` or assembler code. It has no callback integration and no output-format involvement.

## Risks
The function writes to stdout unconditionally, so using it in production paths would change assembler output. `expr_type()` uses a static buffer for segment names, making it unsuitable for concurrent formatting or nested calls. It reflects internal type values, so changes to expression constants or register ranges need corresponding awareness here.

## Test/Build Signals
Build coverage should ensure `nasm_reg_names`, expression constants, and `location` symbols are available. Manual debug checks can dump simple, unknown, WRT, register, and segment-base expressions to confirm readable output.
