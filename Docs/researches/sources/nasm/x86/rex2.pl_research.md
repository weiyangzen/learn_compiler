# Research: sources/nasm/x86/rex2.pl

## Purpose
This Perl filter annotates instruction rows with `NOAPX` when they are not encodable with APX REX2, reducing clutter in the source instruction table.

## Important APIs/Data Structures
The script has no named functions. Its logic is a line-by-line regex predicate that preserves each input line and conditionally appends `,NOAPX`.

## Control Flow
For every stdin line, it chomps and prints the original text. If the line is not a comment and does not already mention REX2/VEX/EVEX/XOP, `NOAPX`, `NOLONG`, disallowed maps, or other excluded patterns, and if its opcode bytes indicate forms that cannot be REX2-encoded, it appends `,NOAPX`. It then prints a newline.

## Dependencies
It depends on instruction-table textual conventions: comments use `#`, flags are comma-separated, opcode maps appear as tokens like `0f38`, and byte opcodes are lowercase hex tokens.

## Integration Points
This filter is part of the x86 instruction data preparation pipeline for APX/REX2 metadata. Its output is later consumed by `preinsns.pl` or `insns.pl` as annotated instruction data.

## Risks
Regex classification can mislabel instructions if the instruction table syntax changes. False `NOAPX` blocks valid REX2 forms; missing `NOAPX` may let the main generator consider invalid APX encodings.

## Test/Build Signals
Useful signals are diffs of generated instruction data after APX changes and assembler tests for REX2-eligible versus ineligible legacy opcodes.
