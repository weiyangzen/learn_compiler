# Research: sources/newlib-cygwin/include/opcode/dlx.h

## Purpose
`dlx.h` contains the DLX instruction opcode constants and an in-header static opcode table for assembler/disassembler use. Unlike many neighboring opcode headers, it defines `dlx_opcodes` and `num_dlx_opcodes` directly in every including translation unit.

## Important APIs/Data Structures
`struct dlx_opcode` stores an instruction name, 32-bit opcode word, and operand-format string. The format characters document register fields (`a`, `b`, `c`), function bits (`f`), unsigned and signed immediates (`i`, `I`), PC-relative displacement (`d`), 26-bit jump immediate (`D`), no-operand form (`N`), and register-or-immediate macro operand (`P`). Macro constants cover R-type function codes, major opcodes, load/store opcodes, branch/jump opcodes, trap/break/RFE opcodes, and special RTL-supported operations such as `mvts`, `mvfs`, `bswap`, and `lut`.

## Control Flow
Consumers iterate over `dlx_opcodes` until the dummy empty-name entry, or use `num_dlx_opcodes` to exclude that sentinel. Assembly maps a mnemonic and operand pattern to an opcode word, then inserts register/immediate fields according to the `args` string. Disassembly masks or compares major opcode/function fields, then prints operands using the same `args` string. Macro mnemonics such as `mov`, `movu`, `call`, and `retr` reuse real opcodes with different operand interpretation.

## Dependencies
The header has no include guard and defines a `static const` table plus a file-scope `const unsigned int num_dlx_opcodes`. The table is self-contained, but including this header in multiple C files creates separate internal `dlx_opcodes` copies and external-linkage `num_dlx_opcodes` definitions unless the surrounding build handles it. Consumers must provide all parsing, field insertion/extraction, and relocation behavior.

## Integration Points
The opcode table is the direct integration surface for DLX GAS and GDB disassembly. Opcode constants provide shared names for table entries and any target code that decodes raw instruction words. The sentinel entry is an integration convenience for code that peeks at the next entry while scanning.

## Risks
The missing include guard and non-static `num_dlx_opcodes` definition can cause duplicate-definition or repeated-include problems. Some macros are defined without values (`LDSTBU`, `LDSTHU`, `LDST`), which is safe only if consumers treat them as presence markers. Several comments note discrepancies between Hennessy's book and the RTL implementation; changing those opcodes requires target-behavior confirmation. The operand string mini-language is not type checked, so spelling mistakes become assembler/disassembler bugs.

## Test/Build Signals
Build signals include successful compilation of every translation unit that includes `dlx.h`, especially duplicate-symbol checks around `num_dlx_opcodes`. Behavioral signals include round-trip tests for R-type ALU operations, signed and unsigned immediates, loads/stores, branches, jumps, traps, macro mnemonics, and the RTL-only special operations. Boundary tests should cover immediate sign extension, PC-relative displacements, and sentinel handling.
