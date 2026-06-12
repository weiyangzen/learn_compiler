# Research: sources/yasm/modules/preprocs/gas/gas-eval.c

Purpose: Provides the GAS preprocessor expression evaluator used by conditionals, `.set/.equ`, `.rept`, and symbol substitution.

Important APIs/data structures: The public function is `evaluate()`. It consumes scanner callbacks returning `struct tokenval` tokens and builds `yasm_expr` trees. Static parser functions implement relational/logical mode (`rexp*`) and arithmetic/bitwise precedence (`expr*`). A supplied `yasm_symtab *` resolves preprocessor defines.

Control flow: `evaluate()` chooses either extended relational/logical parsing when `CRITICAL` is set or ordinary expression parsing otherwise, initializes static scanner/error/symbol globals, obtains the first token if needed, and parses through `bexpr()`. Atom parsing handles integers, identifiers, `$`, `$$`, unary operators, and parentheses.

Dependencies: Includes libyasm core, intnum, expr, and symrec headers plus `gas-eval.h`. It depends on caller-provided scanner and error callbacks rather than owning tokenization.

Integration points: `gas-preproc.c` supplies `gas_scan()` and `gas_err()` and passes its define symbol table. The evaluator returns expressions that the preprocessor folds to integers via `yasm_expr_get_intnum()`.

Risks: Static globals make the evaluator non-reentrant. Undefined preprocessor symbols are converted to diagnostic plus integer fallback, which affects conditional behavior after an error. `SEG` is parsed but reported unsupported.

Test/build signals: GAS `.if`, `.set`, macro defaults, and `.rept` counts indirectly validate this evaluator. Compilation is wired through GAS preprocessor build metadata.
