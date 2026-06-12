# Research: sources/nasm/asm/eval.h

## Purpose
`eval.h` declares the public interface for the assembler expression evaluator implemented by `eval.c`.

## Important APIs/Data Structures
- `evaluate(scanner sc, void *scprivate, struct tokenval *tv, int *fwref, bool critical, struct eval_hints *hints)` parses tokens from a scanner into an `expr *` vector.
- `eval_cleanup()` frees evaluator temporary storage at shutdown.
- The signature depends on core NASM scanner, token, expression, operand-flag, and hint types defined elsewhere.

## Control Flow
The header contains declarations only. Runtime control begins when callers provide a scanner and current token value to `evaluate()`. The returned vector is owned by evaluator temporary storage and is later released by `eval_cleanup()` or overwritten by subsequent evaluations.

## Dependencies
The header depends on `nasm.h` being included before or through surrounding code for `expr`, `scanner`, `struct tokenval`, and `struct eval_hints` definitions. It is consumed by directive parsing, standard boolean parsing, and operand expression parsing.

## Integration Points
`directiv.c`, `getbool.c`, and parser code call `evaluate()` with `stdscan` or another scanner. Consumers pass `critical` to choose strict undefined-symbol behavior and can pass `fwref`/`hints` to collect forward-reference and addressing hints.

## Risks
Because this header exposes only a pointer return with implicit evaluator-managed lifetime, callers need to understand that returned expressions are temporary. Misusing `critical`, passing a stale token, or passing an inappropriate scanner-private pointer can change diagnostics or leave tokens unconsumed.

## Test/Build Signals
Compile checks should ensure all evaluator callers see the same signature. Behavioral tests should exercise calls with and without `fwref`, with `critical` both true and false, and with null versus populated `eval_hints`.
