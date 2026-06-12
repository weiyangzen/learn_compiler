# Research: sources/newlib-cygwin/newlib/libc/string/uniset

## Purpose
Perl Unicode subset manager used by the width-table generation scripts.

## Important APIs/Data Structures
Commands include set additions/removals from files, UTF-8 text, ranges, and Unicode categories; output modes include `table`, `compact`, `c`, `nr`, `sources`, and `utf8-list`; modifiers include `html` and `ucs`.

## Control Flow
It loads Unicode names/categories from `UnicodeData.txt`, block ranges from `Blocks.txt`, maintains set membership in hashes/ranges, applies command-line operations in order, and prints the requested representation.

## Dependencies
Requires Perl 5.14, UTF-8 I/O, `FindBin`, and Unicode database files found beside the script or in a derived share path.

## Integration Points
Used by `mkunidata`, `mkwide`, and `mkwidthA` to transform Unicode properties into C interval tables and compact set files.

## Risks
The script encodes assumptions from older Unicode versions in helper functions, and missing or newer-format Unicode data can fail parsing.

## Test/Build Signals
Run `uniset +cat=Mn nr`, compact/range inputs, and `c` output against known Unicode data; generation scripts provide integration coverage.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/uniset` from work item `group_006663`. The source has 697 line(s); extracted symbols: No direct symbols were extracted from this source..
