# Research: sources/newlib-cygwin/newlib/libc/string/mkunidata

## Purpose
Shell driver that generates Unicode width tables used by wide-character display width code.

## Important APIs/Data Structures
Command-line options are `-h`, `-u`, and `-i`; generated outputs are `combining.t`, `ambiguous.t`, and `wide.t`.

## Control Flow
It optionally downloads Unicode data or copies it from `/usr/share/unicode/ucd`, verifies `uniset` plus `UnicodeData.txt`, `Blocks.txt`, and `EastAsianWidth.txt`, then invokes `uniset`, `mkwidthA`, and `mkwide` to emit C interval tables.

## Dependencies
Requires POSIX shell tools, `curl`, `gzip`, `tar`, local `uniset`, Unicode data files, and the sibling scripts `mkwidthA` and `mkwide`.

## Integration Points
Feeds generated table files consumed by wide-character width implementation and therefore impacts `wcwidth`/`wcswidth` behavior.

## Risks
Network downloads make `-u` non-hermetic, Unicode version drift changes generated tables, and missing local data silently skips generation after a message.

## Test/Build Signals
Run with existing Unicode data and confirm the three `.t` files regenerate; build `wcwidth` users and compare known combining, ambiguous, and wide code points.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/mkunidata` from work item `group_006663`. The source has 73 line(s); extracted symbols: No direct symbols were extracted from this source..
