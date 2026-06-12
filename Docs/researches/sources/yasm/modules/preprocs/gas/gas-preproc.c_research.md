# Research: sources/yasm/modules/preprocs/gas/gas-preproc.c

Purpose: Implements a GAS-compatible preprocessor for comments, conditionals, includes, symbols, macros, `.rept` blocks, line buffering, and output line mapping.

Important APIs/data structures: `yasm_preproc_gas` owns the input file, define symbol table, deferred defines, conditional depth, block-comment state, expression scanner state, buffered-line queues, include stack, macro list, line counters, linemap, errwarns, and fatal-error flags. Helper structures include `buffered_line`, `included_file`, `macro_entry`, `deferred_define`, and `expr_state`. The exported module is `yasm_gas_LTX_preproc`.

Control flow: `gas_preproc_get_line()` loops until `process_line()` yields a real parser line, applying comment stripping, conditional skipping, include expansion, `.set/.equ/.equiv`, macro definition/expansion, `.rept` capture/expansion, and define substitution. `read_line()` prioritizes buffered expansion lines over physical file input and maintains virtual/source line numbers.

Dependencies: Includes `libyasm.h` and `gas-eval.h`; uses queue/list macros, yasm file include helpers, linemap APIs, errwarn propagation, symbol tables, expression evaluation, and memory utilities.

Integration points: Used when GAS parser selects the `gas` preprocessor. It feeds fully processed lines to parser code, updates the same linemap used for diagnostics, and exposes predefine/include hooks through `yasm_preproc_module`.

Risks: Line buffering and ownership are complex around nested macros, includes, and repeats. Some preprocessor API hooks are TODOs. Expression substitution depends on critical expression evaluation and local define table semantics, so `.set` redefinition timing is a compatibility risk.

Test/build signals: GAS bin tests for comments, macros, `.set`, strings, and `.rept` variants are strong signals. The main GAS parser tests also depend on correct preprocessed line delivery.
