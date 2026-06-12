# Research: sources/yasm/modules/preprocs/nasm/nasm-eval.h

Purpose: Declares the NASM preprocessor expression evaluator entry point.

Important APIs/data structures: The sole API is `nasm_evaluate(scanner sc, void *scprivate, struct tokenval *tv, int critical, efunc report_error)`, which returns a `yasm_expr *` built from scanner tokens.

Control flow: Callers provide scanner state and an initial token value; the implementation parses according to NASM preprocessor precedence and reports errors through the callback.

Dependencies: Relies on NASM preprocessor definitions for `scanner`, `tokenval`, `efunc`, and `CRITICAL`, plus libyasm expression types.

Integration points: Included by NASM preprocessor implementation files and compiled through the NASM preprocessor build metadata.

Risks: The compact header hides ownership expectations: returned expressions must be destroyed by callers, while token lifetimes belong to the scanner/evaluator interaction.

Test/build signals: Any target compiling `preproc_nasm` validates this declaration against `nasm-eval.c`.
