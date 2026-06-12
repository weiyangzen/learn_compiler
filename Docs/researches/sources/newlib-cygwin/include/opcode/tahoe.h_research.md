# Research: sources/newlib-cygwin/include/opcode/tahoe.h

## Purpose

`tahoe.h` provides a static Tahoe opcode table for assembler/disassembler support. It maps lowercase instruction mnemonics to an operand-encoding string and numeric opcode. The table appears self-contained and is structured for simple linear or indexed lookup by mnemonic until an empty sentinel entry.

## Important APIs/Data Structures

The file defines `tahoe_opcodeT` as `int` unless the includer has already defined it, allowing a consumer to override opcode storage width. `struct vot_wot` stores `args` and `code`, where `args` is a compact operand recipe and `code` is the opcode value. `struct vot` pairs a mnemonic `name` with a `struct vot_wot detail`.

Compatibility macros alias field names: `vot_how` to `args`, `vot_code` to `code`, `vot_detail` to `detail`, and `vot_name` to `name`. The static `votstrs[]` table contains the actual instruction records. The final `{ "", "" }` entry is the end sentinel.

## Control Flow

There is no executable control flow in this header. Consumers traverse `votstrs[]`, compare `vot_name` with source/disassembly text, then use `vot_detail.vot_how` to parse or print operands and `vot_detail.vot_code` to encode/decode opcodes. The sentinel empty mnemonic provides table termination rather than an exported count.

## Dependencies

The table depends on a separate interpretation of the operand-format strings. The strings use compact letters such as `r`, `w`, `m`, `b`, `l`, `q`, `a`, and `v` in combinations like `rlml`, `bb`, `abab`, or `rlrqwlwl`; this file does not define their parser. It also depends on any includer deciding whether `tahoe_opcodeT` should be wider than `int`. There are no include guards, so repeated inclusion would create duplicate `static` objects per translation unit.

## Integration Points

`votstrs[]` is the integration point for Tahoe instruction recognition. The table includes normal arithmetic, branches, floating-point operations, calls, traps, string/move operations, processor-register access, and aliases sharing the same opcode, such as `bneq`/`bnequ`, `beql`/`beqlu`, `bcs`/`bgequ`, and `bcc`/`blssu`. Because the table is static in the header, each source file including it gets a private copy.

## Risks

Putting a large static table in a header can increase object size if included by multiple translation units. There is no const qualification on strings or tables, so accidental mutation is possible in C code even though the values should be immutable metadata. The sentinel initializer has a different visual shape than normal entries and relies on aggregate initialization to zero the missing opcode field. Opcode aliases are intentional, so consumers cannot assume opcode-to-mnemonic uniqueness.

## Test/Build Signals

Build signals include successful compilation of the Tahoe assembler/disassembler source that includes this header and expects `votstrs[]` to be available. Functional tests should assemble/disassemble representative instructions from each operand pattern family, plus alias pairs that share opcodes. A useful table-integrity check is that iteration stops at the empty-name sentinel and that no real mnemonic after the sentinel is ignored.
