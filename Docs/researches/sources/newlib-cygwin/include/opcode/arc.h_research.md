# Research: sources/newlib-cygwin/include/opcode/arc.h

## Purpose

`arc.h` defines ARC opcode table structures, operand descriptions, CPU/machine bitmasks, extension hooks, and lookup APIs for assembler and disassembler support. It supports built-in ARC instruction definitions plus runtime extension opcodes and operands.

## Important APIs and Data Structures

- Machine constants `ARC_MACH_5`, `ARC_MACH_6`, `ARC_MACH_7`, `ARC_MACH_8`, and `ARC_MACH_BIG` encode CPU type and endianness in flag fields.
- `arc_insn` is the instruction word type.
- `struct arc_opcode` contains syntax text, mask/value matching fields, flags, and linked-list pointers for assembly and disassembly lookup chains.
- Opcode helpers include `ARC_OPCODE_CPU`, `ARC_OPCODE_MACH`, `ARC_HASH_OPCODE`, `ARC_HASH_ICODE`, `ARC_OPCODE_NEXT_ASM`, and `ARC_OPCODE_NEXT_DIS`.
- `struct arc_operand_value` and `struct arc_ext_operand_value` describe named registers, suffixes, and extension operand values.
- `struct arc_operand` describes operand format character, bit width, shift, flags, and optional insert/extract callbacks.
- Operand flags cover suffixes, relative/absolute branches, addresses, long immediates, signed and sign-optional ranges, fake operands, jump flags, warning/error signaling, load/store classification, and modifier categories.
- Public tables and APIs include `arc_operands`, `arc_opcodes`, suffix/register tables, `arc_opcode_init_tables`, `arc_opcode_lookup_asm`, `arc_opcode_lookup_dis`, `arc_opcode_supported`, `arc_opval_supported`, `arc_opcode_limm_p`, and extension suffix helpers.

## Control Flow

Initialization with `arc_opcode_init_tables` builds lookup chains based on the selected machine. Assembly hashes mnemonics by first letter, walks `next_asm` entries, parses syntax and operands, and uses each operand's insert callback or default mask/shift insertion. Disassembly hashes by top instruction bits, walks `next_dis`, checks mask/value pairs, and extracts operands, including optional long immediate words.

Extension opcodes and operands are inserted through global linked lists. The header documents that extension definitions are inserted at the front so newer definitions override older ones under the Metaware-style extension model.

## Dependencies

The header is mostly self-contained, but its callbacks and table declarations depend on implementation files that define ARC opcode tables, suffix/register value tables, operand maps, and extension storage. Consumers must call the initialization APIs before support predicates such as `arc_opcode_supported`.

## Integration Points

This file is a shared GAS/GDB/binutils interface. GAS relies on syntax strings, operand callbacks, fixup adjustment, long-immediate detection, and no-shortcut register restrictions. Disassemblers rely on mask/value matching, operand extraction, branch classification, and support filtering by machine and endianness.

## Risks

Machine bits and ordinary opcode flags share one integer, so new flag values must respect `ARC_MACH_MASK` and `ARC_OPCODE_FLAG_START`. Insert/extract callbacks can report warnings or invalid operands while still returning values. Extension linked-list ordering changes override behavior. Long immediate handling uses paired instruction words, so callers must preserve the expected array layout for extraction.

## Test and Build Signals

Signals include successful opcode table initialization for each ARC machine, correct assembly/disassembly lookup hash behavior, expected support filtering for opcodes and operand values, correct handling of long immediates and branch fixups, extension opcode override behavior, and proper enforcement of read-only/write-only/no-shortcut register restrictions.
