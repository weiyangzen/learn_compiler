# Research: sources/nasm/misc/fmtinsns.pl

## Purpose
Formats NASM instruction table lines, realigning columns and normalizing mnemonic/flag casing for `insns.dat`-style data.

## Important APIs/Data Structures
Uses `@cols = (0, 16, 48, 96)` as tab-stop targets. Each non-comment line is parsed into four fields: mnemonic, operands, encoding, and flags.

## Control Flow
Reads stdin line by line, skips blank/comment-only formatting changes, parses instruction records with a regular expression, uppercases selected fields, strips trailing commas from flags, and reconstructs the row using tabs to reach configured columns.

## Dependencies
Requires Perl only. It assumes NASM instruction database syntax with four whitespace-delimited fields, except that the encoding field can be bracketed.

## Integration Points
Used as a developer maintenance tool for instruction metadata. Its output feeds instruction generation pipelines that expect stable column layout and canonical names.

## Risks
Rows that do not match the exact four-field pattern pass through unchanged. The special lower-case `cc` convention is hard-coded and may miss future naming exceptions.

## Test/Build Signals
A useful check is piping a representative `insns.dat` fragment through the script and verifying idempotent output on a second pass.
