# Research: sources/yasm/modules/parsers/gas/gas-parse.c

Purpose: Implements the GAS-compatible recursive-descent parser for labels, directives, expressions, operands, instructions, sections, data emission, alignment, and line markers.

Important APIs/data structures: `dir_lookup` maps GAS directive names to handler functions in a HAMT. Major helpers include `parse_line()`, `parse_instr()`, `parse_operand()`, `parse_memaddr()`, `parse_expr*()`, `define_label()`, `define_lcomm()`, `gas_get_section()`, `gas_switch_section()`, `gas_parser_align()`, and `gas_parser_dir_fill()`. Directive handlers cover `.align`, `.org`, `.local`, `.comm`, data widths, strings, LEB128, floats, sections, `.skip/.space/.fill/.zero`, `.intel_syntax/.att_syntax`, `.equ/.set`, `.file`, and `.line`.

Control flow: `gas_parser_parse()` builds the directive lookup table, repeatedly lexes a line, calls `parse_line()`, demands end-of-line, propagates diagnostics, appends returned bytecode to the current section, saves source text if requested, and advances the linemap. `parse_line()` first tries instruction parsing, then handles directives, labels, equates, object directives, and CPP/NASM line markers. Expression parsing is precedence-based from unary atoms through multiplicative, bitwise, and additive operators.

Dependencies: Includes `libyasm.h`, math/ctype/limits headers, and `gas-parser.h`. It depends on libyasm symbol tables, bytecode constructors, object-format section directives, architecture operand parsing, data-value APIs, error/warning propagation, and HAMT lookup.

Integration points: Called from `gas_parser_do_parse()` in `gas-parser.c`; accepts tokens from `gas_parser_lex()`; delegates Intel syntax instructions to `parse_instr_intel()`. Object-format integration goes through `yasm_object_directive()` and `yasm_objfmt_section_switch()`.

Risks: The parser owns many token payloads and must destroy or transfer them consistently. GAS compatibility has ambiguous cases between directives, labels, instruction names, local numeric labels, and section flags. Line-marker behavior changes depending on preprocessor mode, and `.align` semantics are partly architecture/object-format dependent.

Test/build signals: The listed GAS `.asm` regressions cover comments, `.rept`, macro-expanded input, `.set`, line diagnostics, section alignment, LEB128, local commons, segment prefixes, register groups, and Intel syntax. `gas_test.sh` and `gas_bin_test.sh` provide the primary build-time signals.
