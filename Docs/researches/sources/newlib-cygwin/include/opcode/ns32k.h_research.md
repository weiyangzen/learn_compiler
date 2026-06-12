# Research: sources/newlib-cygwin/include/opcode/ns32k.h

## Purpose
`ns32k.h` embeds the opcode table and parsing metadata for National Semiconductor 32k GAS support. It describes operand grammar, model defaults, opcode widths, and per-instruction availability.

## Important APIs/Data Structures
`DEF_MODEC` and `DEF_MODEL` set default CPU/model compatibility values, optionally altered by `SEQUENT_COMPATABILITY`. `struct ns32k_opcode` is the active table entry type and includes mnemonic, opcode bit lengths, opcode value, operand grammar, operand size, default arguments, and model bounds. The file also contains disabled/commented legacy structures (`not_wot`, `not`) behind `#ifdef comment`.

The large opcode table is defined in the header. Operand grammar characters cover general integer/floating/address forms, displacements, register forms, quick immediates, processor registers, and string instruction operands. `MAX_ARGS` and `ARG_LEN` size parser-side buffers.

## Control Flow
The assembler first finds an opcode entry, then matches source operands against the entry's operand-field string. Operand parsing mutates opcode bits or appends encoded data. Model fields gate instruction availability, and conditional sections alter `bsr` or `svc` operand handling for compatibility modes.

## Dependencies
The file has no conventional include guard in the inspected content. It depends on compile-time defines such as `SEQUENT_COMPATABILITY` and `NS32K_SVC_IMMED_OPERANDS` to alter defaults and table rows.

## Integration Points
It integrates NS32K GAS instruction parsing, compatibility modes, model selection, displacement/immediate encoding, and mnemonic lookup.

## Risks
The header defines table data directly, so multiple inclusion can create duplicate definitions. Compile-time compatibility options change opcode semantics. Operand strings are compact and easy to desynchronize from parser code. Default model values affect broad instruction availability.

## Test/Build Signals
Signals include NS32K GAS builds under default and compatibility defines, assembly tests for branch/service-call differences, model-gating tests, and parser tests for all operand grammar categories.
