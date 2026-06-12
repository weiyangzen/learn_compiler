# Research: sources/newlib-cygwin/newlib/libc/string/mkwidthA

## Purpose
Generates the `WIDTH-A` compact set for Unicode East Asian Ambiguous width characters.

## Important APIs/Data Structures
No formal options; output file is `WIDTH-A` and temporary input is `width-a-new`.

## Control Flow
It ensures `EastAsianWidth.txt` and `UnicodeData.txt` are available, extracts lines with width property `A`, writes a header, converts the set to compact form through `uniset`, and removes the temporary file.

## Dependencies
Depends on shell, `make`, `sed`, local `uniset`, and Unicode data files.

## Integration Points
`mkunidata` consumes `WIDTH-A` to build `ambiguous.t` for display width calculations.

## Risks
Ambiguous-width policy is data-driven; stale Unicode inputs or failed `uniset` execution directly affect terminal-width behavior.

## Test/Build Signals
Run as part of `mkunidata`; verify `WIDTH-A` exists, is compact, and produces expected ambiguous characters when passed back to `uniset`.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/mkwidthA` from work item `group_006663`. The source has 21 line(s); extracted symbols: No direct symbols were extracted from this source..
