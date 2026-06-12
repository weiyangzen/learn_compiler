# Research: sources/newlib-cygwin/include/opcode/hppa.h

## Purpose
`hppa.h` defines the PA-RISC opcode table shape and the static PA opcode table used by GAS and GDB disassembly. It also documents the operand-format character language that encodes PA-RISC registers, immediates, displacements, completers, floating-point fields, nullification, and architecture variants.

## Important APIs/Data Structures
`struct pa_opcode` stores mnemonic, `match` bits, `mask` bits, operand-format string, architecture enum value, and flags. `FLAG_STRICT` marks entries whose match errors should cause the opcode to be skipped. The static `pa_opcodes[]` table contains real instructions and pseudo-instructions, with `NUMOPCODES` computing its length. Operand-format macros at the end expose selected format characters such as `PA_IMM11_AT_31`, `PA_IMM14_AT_31`, `PA_IMM21_AT_31`, `PA_DISP12`, and `PA_DISP17`, and `N_HPPA_OPERAND_FORMATS` defines the small exported operand-format count.

## Control Flow
Assembly searches `pa_opcodes` by mnemonic, relying on the documented ordering rules: same mnemonics must be consecutive, strict forms precede loose forms, register-index variants precede immediates, and implicit addressing precedes explicit addressing. The assembler parses each `args` character sequence and emits fields into a 32-bit instruction when `match`/`mask` and architecture constraints allow it. Disassembly scans the same table to find a matching `(insn & mask) == match` entry, then prints operands according to the character language.

## Dependencies
This header assumes `enum pa_arch` and values such as `pa10`, `pa11`, `pa20`, and `pa20w` are declared before `struct pa_opcode` and `pa_opcodes[]` are compiled. It also uses a compatibility `const` macro for non-ANSI compilers. Consumers must implement all operand-format parsing and architecture filtering; this header only provides the table and format documentation.

## Integration Points
The `pa_opcodes[]` table integrates PA-RISC assembler matching, disassembler matching, pseudo-instruction expansion, architecture promotion, and strict versus non-strict opcode selection. The operand character language is the main contract with target-specific operand insertion/extraction code. `NUMOPCODES` is the table-size integration macro expected by consumers.

## Risks
Opcode order is explicitly behavior-critical; moving entries can break assembler matching, architecture promotion, or disassembler output. The dependency on externally declared `enum pa_arch` makes include order important. The table is static in the header, so each including translation unit gets a private copy. The operand character language is dense and partly prefix-based, so adding a new character can conflict with existing exact-match or completer syntax.

## Test/Build Signals
Build signals include successful compilation in a context where `enum pa_arch` is already available and no duplicate external symbols are emitted. Behavioral signals include PA-RISC assembler/disassembler round trips for strict and loose forms, register-index versus immediate variants, implicit addressing, pseudo-instructions like `ldi`, branch nullification, wide-mode immediates, floating-point operands, and architecture-specific PA 1.0/1.1/2.0 forms.
