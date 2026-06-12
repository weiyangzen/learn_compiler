# Research: sources/nasm/asm/eval.c

## Purpose
`eval.c` implements NASM's expression evaluator. It parses scanner tokens into NASM expression vectors, supports arithmetic, logical, conditional, relational, segment, WRT, string functions, integer functions, floating-point conversion operators, symbols, registers, `$`, and `$$`.

## Important APIs/Data Structures
- `evaluate(scanner sc, void *scprivate, struct tokenval *tv, int *fwref, bool critical, struct eval_hints *hints)` is the exported evaluator.
- `eval_cleanup()` frees temporary expression-vector storage.
- `expr` vectors are temporary arrays of `{type, value}` terms terminated by type `0`.
- Temporary builders `begintemp()`, `addtotemp()`, and `finishtemp()` allocate expression vectors for the current evaluation.
- `struct eval_hints` is updated for effective-address base/index selection.
- `critical` controls whether undefined symbols are errors or unknown expressions.
- `opflags` receives forward/external-reference flags for operands.

## Control Flow
`evaluate()` initializes scanner globals, clears temporary vectors, primes the token stream, parses a base expression, optionally parses a `WRT` expression, strips far-absolute segment parts, appends WRT information, and returns the vector.

The parser is recursive descent. `cexpr()` handles ternary `?:`; `rexp0()` through `rexp3()` handle logical and relational operators; `expr0()` through `expr5()` handle bitwise, shift, additive, and multiplicative operators; `expr6()` handles unary operators, functions, parentheses, literals, registers, labels, `$`, `$$`, and decorators. Vector operations use `add_vectors()` and `scalar_mult()` to combine relocation/register/simple/unknown terms while preserving some far-absolute cases.

Symbol references call `lookup_label()`. In non-critical mode unresolved labels become `EXPR_UNKNOWN` and set `OPFLAG_FORWARD`; in critical mode they report an undefined-symbol error. `$` and `$$` use `location` or `absolute` depending on `[ABSOLUTE]` state. `SEG` uses `ofmt->segbase()` for segment-base resolution. Floatize functions call `float_const()` and return a simple scalar containing the low bytes of the requested float encoding.

## Dependencies
The evaluator depends on token definitions and scanner callbacks from `nasm.h`, diagnostics from `error.h`, expression classification helpers, labels (`lookup_label()`, `local_scope()`), float conversion (`floats.h`), assembler state from `assemble.h`, `ofmt->segbase()`, `location`, `absolute`, `in_absolute`, and assembler limits (`nasm_limit[LIMIT_EVAL]`).

## Integration Points
- Parser code calls `evaluate()` to resolve operand expressions.
- Directive handling uses it for constant/alignment/absolute expressions and boolean options.
- The label manager is queried for symbol segment/offset/type.
- Effective-address generation consumes expression vectors containing register terms and base/index hints.
- Float constants and string transforms integrate through floatize and string-function expression operators.
- Output relocation decisions later depend on `EXPR_SEGBASE`, `EXPR_WRT`, `EXPR_UNKNOWN`, and simple terms produced here.

## Risks
The evaluator stores parse state in file-static globals, so it is not reentrant. Temporary expression vectors are reused and freed on each evaluation; callers must not assume persistence beyond normal NASM usage. Unknown expressions are deliberately optimistic in non-critical passes, which can defer errors. Vector arithmetic involving segment terms is subtle, especially far-absolute, WRT, and self-relative cases. Shift and division operations assume scalar operands and must guard divide-by-zero. The deadman limit prevents runaway recursion but can reject very long valid expressions.

## Test/Build Signals
Tests should cover operator precedence, ternary expressions, logical vs bitwise operators, signed and unsigned division/modulo, shifts, `SEG`, `WRT`, `$`/`$$`, undefined symbols in critical and non-critical modes, register expressions for addresses, string functions, floatize operators, `ilog2*` functions, character constants, expression-length limits, and preprocess-only mode errors for symbol references.
