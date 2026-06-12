# Research: sources/yasm/modules/parsers/gas/gas-parser.c

Purpose: Registers the GAS-compatible parser modules and creates the per-parse `yasm_parser_gas` state used by the lexer/parser implementation.

Important APIs/data structures: The public module exports are `yasm_gas_LTX_parser` and `yasm_gnu_LTX_parser`. The central data structure is `yasm_parser_gas`, initialized here with object, preprocessor, linemap, error collector, scanner, local-label counters, line-marker state, and syntax mode. The valid preprocessors array allows `gas`, `raw`, `cpp`, and `nasm`.

Control flow: `gas_parser_do_parse()` initializes state, detects whether the active preprocessor is CPP or NASM, calls `gas_parser_parse()`, checks for EOF inside a comment, deletes scanner state, frees saved local-label/file strings, and finalizes unresolved symbols as externs.

Dependencies: Includes `util.h`, `libyasm.h`, and `gas-parser.h`; calls scanner, section bytecode, linemap, warning, and symbol-table finalization APIs from libyasm.

Integration points: The module table is consumed by Yasm's parser registry. Its default preprocessor keyword is `gas`, while `gnu` aliases the same parser implementation. The flags `is_cpp_preproc` and `is_nasm_preproc` steer line-marker token behavior in the lexer/parser path.

Risks: Parser lifecycle correctness depends on freeing token-owned strings and finalizing symbols after parse; EOF-in-comment reporting adjusts line numbers manually. Any new preprocessor keyword must match line-marker expectations in the scanner.

Test/build signals: GAS parser tests are wired by `sources/yasm/modules/parsers/gas/tests/Makefile.inc` and the bin sub-suite. Successful runs through `gas_test.sh` and `gas_bin_test.sh` exercise this module registration and parse entry path.
