# Research: sources/yasm/modules/preprocs/gas/gas-eval.h

Purpose: Declares the GAS preprocessor expression evaluator interface, token model, scanner callback, error callback, and severity/token constants.

Important APIs/data structures: `efunc` reports evaluator errors, `struct tokenval` carries token type, integer values, and string pointers, `scanner` abstracts tokenization, `enum` token constants define identifiers, numbers, shifts, signed division/modulo, comparisons, logical operators, `SEG`, `WRT`, and floats. `CRITICAL` enables extended relational/logical parsing.

Control flow: The header defines the calling convention for `evaluate()`: callers initialize or invalidate the first token, provide scanner/error callbacks, choose critical mode, and optionally pass a symbol table for define resolution.

Dependencies: Requires libyasm integer/expression/symbol types through including translation units.

Integration points: Used by `gas-preproc.c` and implemented by `gas-eval.c`. It is also listed in GAS preprocessor build inputs.

Risks: Token constants overlap ASCII values intentionally, so scanner implementations must return exactly this contract. The evaluator API exposes NASM-derived severity constants even though GAS preprocessor maps them into Yasm diagnostics.

Test/build signals: Build success for `preproc_gas` and behavior of GAS conditional/repeat tests validate this header contract.
