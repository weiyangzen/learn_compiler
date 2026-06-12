# Research: sources/yasm/modules/parsers/nasm/nasm-parser.c

Purpose: Registers NASM and TASM parser modules and initializes the shared NASM-family parser state.

Important APIs/data structures: `nasm_do_parse()` builds `yasm_parser_nasm`, sets `tasm`/`masm` mode flags, scanner state, local-label base, absolute-section state, and previous bytecode pointer. Exports include `yasm_nasm_LTX_parser` and `yasm_tasm_LTX_parser`; both use standard macros generated into `nasm-macros.c`.

Control flow: NASM parsing calls `nasm_do_parse(..., tasm=0)`. TASM parsing first makes the symbol table case-insensitive, disables implicit size override warnings, and calls `nasm_do_parse(..., tasm=1)`. After `nasm_parser_parse()`, local-label memory is freed and symbols are finalized without converting undefined names to externs.

Dependencies: Includes `util.h`, `libyasm.h`, and `nasm-parser.h`; also includes generated macro data. It depends on warning controls, symbol-table case settings, scanner initialization, section bytecode state, and parser module registration.

Integration points: NASM accepts `raw` and `nasm` preprocessors; TASM accepts `raw` and `tasm`. The parser module tables are the registry-facing integration points for syntax selection (`-p nasm` or `-p tasm`).

Risks: NASM and TASM share the parse implementation but differ in case sensitivity, warnings, local-label rules, and syntax affordances. Changes in shared parser state initialization can regress both dialects.

Test/build signals: NASM tests, NASM orphan-warning tests, and TASM tests all exercise this file through module selection and parser initialization.
