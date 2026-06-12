# Research: sources/newlib-cygwin/newlib/libc/string/mkwide

## Purpose
Generates `wide.t`, a C interval table of East Asian wide/fullwidth characters with convex block closure.

## Important APIs/Data Structures
It is a shell script with no formal options; intermediate files include `wide.na`, `wide.fw`, and `wide.blocks`.

## Control Flow
The script ensures Unicode data files exist, extracts Neutral/Ambiguous/Halfwidth and Wide/Fullwidth ranges from `EastAsianWidth.txt`, counts them through `uniset`, checks Unicode blocks for closure, and emits `wide.t`.

## Dependencies
Depends on `make` rules for Unicode data files, `sed`, local `uniset`, `Blocks.txt`, `EastAsianWidth.txt`, and `UnicodeData.txt`.

## Integration Points
Called by `mkunidata`; output is consumed by width logic used from `wcswidth` and related APIs.

## Risks
The closure heuristic can be slow and depends on Unicode block data; failures in temporary-file cleanup may leave stale intermediates.

## Test/Build Signals
Regenerate from known Unicode data and verify `wide.t` changes only when inputs change; spot-check CJK, Hangul, fullwidth, and non-wide ranges.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/mkwide` from work item `group_006663`. The source has 49 line(s); extracted symbols: No direct symbols were extracted from this source..
