# Research: sources/yasm/modules/parsers/gas/gas-parse-intel.c

## Purpose
Bridges the GAS parser to the NASM Intel-syntax instruction parser when GAS input is in Intel mode. It packages the remaining GAS line text, invokes `gas_intel_syntax_parse_instr`, and transfers shared parser state back.

## Important APIs/Data Structures
Exports `parse_instr_intel(yasm_parser_gas *parser_gas)` and declares the external `gas_intel_syntax_parse_instr(yasm_parser_nasm *, unsigned char *)`. The `SET_FIELDS` macro copies shared parser fields between GAS and NASM parser structs.

## Control Flow
The function zeroes a temporary NASM parser, enables the `gas_intel_mode` architecture variable, copies parser state, marks MASM-like parsing, slices the current token stream through newline or continuation text, parses one instruction, copies state back, disables Intel mode, frees the temporary line, and returns the produced bytecode.

## Dependencies
Depends on `util.h`, `libyasm.h`, `gas-parser.h`, and `nasm-parser-struct.h`; it also depends on NASM parser ownership conventions for `prev_bc`, line mapping, preprocessor, and error/warning propagation.

## Integration Points
Called by the GAS parser when Intel syntax is active. It integrates the GAS lexical stream with the NASM instruction grammar while keeping the output bytecode attached to the same Yasm object and error stream.

## Risks
State-copy drift is the main risk: if parser structs gain fields not covered by `SET_FIELDS`, Intel-mode GAS parsing may lose context. Line concatenation and newline trimming are also sensitive for diagnostics and continuation handling.

## Test/Build Signals
Build success verifies struct visibility and the external parser hook. GAS object-format fixtures in this work item provide practical parse signals for `.intel_syntax`-style instruction handling when routed through this bridge.
