# Research: sources/valgrind/auxprogs/dump_insn_ppc.sh

## Purpose

`dump_insn_ppc.sh` disassembles a single PowerPC instruction word supplied as a hexadecimal argument.

## Important APIs and Data Structures

- The script is a zsh script.
- It uses Perl `pack "N"` to create a big-endian 32-bit binary word from the argument.
- `objdump -b binary -m powerpc -EB -D` disassembles the generated word.
- `tail +7` removes objdump header lines.

## Control Flow

The script creates a process-substitution file containing one packed instruction word, passes it to objdump as big-endian PowerPC binary, and prints the disassembly after trimming headers.

## Dependencies

It depends on `/bin/zsh`, Perl, GNU objdump with PowerPC support, and the old `tail +7` syntax.

## Integration Points

This is a developer convenience script for inspecting PowerPC instruction encodings while working on VEX or Valgrind PPC decoding.

## Risks

The script has no argument validation. `tail +7` may fail on systems requiring `tail -n +7`. Process substitution is zsh-specific. Disassembly depends on objdump target support and defaults.

## Test and Build Signals

Signals include invoking the script with a known instruction word and receiving a plausible single-instruction PowerPC disassembly without objdump header noise.
