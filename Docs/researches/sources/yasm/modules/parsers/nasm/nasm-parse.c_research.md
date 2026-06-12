# Research: sources/yasm/modules/parsers/nasm/nasm-parse.c

Purpose: Implements NASM/TASM parsing for directives, labels, equates, data declarations, reserves, `TIMES`, instructions, operands, memory addressing, expressions, absolute sections, and TASM-specific compatibility.

Important APIs/data structures: Major helpers include `nasm_parser_parse()`, `parse_line()`, `parse_directive_valparams()`, `parse_times()`, `parse_exp()`, `parse_instr()`, `parse_operand()`, `parse_memaddr()`, `parse_expr*()`, `nasm_parser_directive()`, `set_nonlocal_label()`, and `define_label()`. `expr_type` restricts expression forms in normal, directive, and data-value contexts.

Control flow: `nasm_parser_parse()` pulls lines from the preprocessor, initializes scanner pointers for each line, parses one expression/directive/instruction line, appends bytecode unless in an absolute section, advances absolute-position expressions for RES* bytecodes, propagates diagnostics, stores source text, and advances the linemap. `parse_line()` handles `%line`, bracketed directives, `TIMES`, labels/equates, TASM `LABEL`/size forms, and instruction/data parsing.

Dependencies: Includes `nasm-parser.h` and NASM preprocessor headers. It depends on libyasm bytecode, symbol, expression, effective-address, architecture, object-directive, and warning/error APIs.

Integration points: Called from the NASM/TASM module initializer. It delegates object directives to `yasm_object_directive()`, uses architecture helpers for instruction parsing and operand construction, and exposes `gas_intel_syntax_parse_instr()` for GAS `.intel_syntax` integration.

Risks: NASM/TASM compatibility creates many ambiguous syntactic forms: local labels, orphan labels, `EQU`, data versus instruction tokens, absolute sections, size overrides, and memory/address expressions. Absolute-section handling assumes only reserve bytecodes advance position.

Test/build signals: Listed NASM/TASM tests cover alignment fills, numeric constants, local labels, orphan warnings, struct/absolute behavior, syntax errors, prefixes, TASM segments, macros, DUP/IRP, and implicit sizes.
