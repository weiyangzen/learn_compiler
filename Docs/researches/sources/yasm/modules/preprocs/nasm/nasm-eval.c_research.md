# Research: sources/yasm/modules/preprocs/nasm/nasm-eval.c

Purpose: Implements the NASM preprocessor expression evaluator used by NASM-family preprocessing logic.

Important APIs/data structures: The public function is `nasm_evaluate()`. The recursive-descent functions mirror NASM precedence, including logical, relational, bitwise, shift, additive, multiplicative, unary, symbol, `$`, `$$`, and numeric atoms. It references external `nasm_symtab` for preprocessor symbol lookup.

Control flow: `nasm_evaluate()` selects extended relational/logical parsing when `CRITICAL` is present, stores scanner/error callbacks in static globals, primes the token stream, and parses via `bexpr()`. Atom parsing reports unsupported `SEG`, undefined symbols, and current/base-position references in the preprocessor.

Dependencies: Includes NASM preprocessor headers (`nasm.h`, `nasmlib.h`, `nasm-eval.h`) and libyasm expression/intnum/symbol types. Token constants and callback typedefs come from the NASM preprocessor environment.

Integration points: Consumed by NASM preprocessor code listed in the same Makefile/CMake module. It is separate from parser expression handling in `nasm-parse.c` and is for preprocessor-time expressions.

Risks: Static evaluator globals make the function non-reentrant. Undefined symbols produce diagnostics with integer fallback, so later processing must respect fatal-error state. The GAS evaluator is similar but not identical, so fixes may need duplication.

Test/build signals: NASM preprocessor module compilation is the direct build signal; parser tests involving macros, conditionals, generated version macros, or preprocessing depend on this evaluator indirectly.
