# Research: sources/newlib-cygwin/newlib/libc/Makefile.unidata

## Purpose
This make fragment coordinates Unicode data refreshes for ctype and string Unicode-derived tables.

## Important APIs/Data Structures
The important targets are unicode-update, unidata, unidata-local, and cleanup. They run ctype/mkunidata and string/mkunidata with download (-u) or installed-data (-i) modes and remove downloaded Unicode data files.

## Control Flow
unicode-update chains unidata then cleanup; unidata enters string and ctype to download/regenerate data; unidata-local copies from the system unicode-ucd package; cleanup removes UnicodeData.txt, Blocks.txt, EastAsianWidth.txt, and tarball artifacts.

## Dependencies
It depends on the ctype and string mkunidata scripts, network access for unicode.org in -u mode, local /usr/share/unicode/ucd files in -i mode, and make shell execution.

## Integration Points
For the listed ctype files, this fragment is the build-maintenance path that refreshes categories.t, categories.cat, and caseconv.t consumed by categories.c, categories.h, and towctrans_l.c.

## Risks
cleanup uses rm without -f, so missing files can fail the cleanup target. Regenerating Unicode tables can change classification semantics broadly, so updates need focused ctype and wide-character regression checks.

## Test/Build Signals
Build signals are regenerated Unicode table files and successful completion of both ctype and string mkunidata scripts. There are no direct unit tests in this fragment.
