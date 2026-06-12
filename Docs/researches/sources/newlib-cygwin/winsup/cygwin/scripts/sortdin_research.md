# Research: sources/newlib-cygwin/winsup/cygwin/scripts/sortdin

## Purpose
This Perl script sorts the export entries of a `.din` file while preserving the header through the `EXPORTS` line. It separates data exports from code exports and writes a normalized order to an output file.

## Important APIs/Data Structures
- `%data` and `%code` group original export lines by a normalized key.
- `@out` accumulates preserved header lines and sorted export lines.
- `$ARGV[0]` is the output filename; stdin supplies the input `.din` content.

## Control Flow
The script copies lines through the first `exports` line. It then reads remaining entries, chooses the data or code hash based on trailing `DATA`, trims leading spaces, uses the first token as a key, strips leading underscores from the key, and stores the full original line. It appends sorted data groups first, then sorted code groups, using reverse lexical order for duplicate lines under the same key. Finally it overwrites the requested file.

## Dependencies
It depends on Perl and the `.din` export grammar. It assumes `exports` appears before entries and that the first whitespace-delimited token is the sort key.

## Integration Points
This script normalizes Cygwin export definition files used by `gendef` and related import/export build steps.

## Risks
The script uses `$arr` without lexical declaration, so strict mode would fail if added. It overwrites the output directly without a temp file. Any export syntax with leading attributes before the symbol may sort incorrectly.

## Test/Build Signals
Fixture tests should cover header preservation, case-insensitive `exports`, data-before-code grouping, leading underscore normalization, aliases, and stable output after repeated runs.
