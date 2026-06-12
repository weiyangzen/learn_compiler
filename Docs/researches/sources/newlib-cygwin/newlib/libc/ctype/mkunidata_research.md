# Research: sources/newlib-cygwin/newlib/libc/ctype/mkunidata

## Purpose
This shell script orchestrates Unicode data acquisition and ctype table regeneration.

## Important APIs/Data Structures
It accepts -h, -u, and -i options, validates UnicodeData.txt, then runs mkcategories and mkcaseconv to generate categories.t/categories.cat and caseconv.t.

## Control Flow
With -u it defines a curl-based wget wrapper and downloads UnicodeData.txt from unicode.org; with -i it copies the system unicode-ucd file; otherwise it uses an existing local file. After validation it invokes the two table generators.

## Dependencies
It depends on sh, curl for download mode, cp for installed-data mode, UnicodeData.txt, mkcategories, and mkcaseconv.

## Integration Points
Makefile.unidata calls this script from the ctype directory, and the generated outputs feed categories.c, categories.h, and towctrans_l.c.

## Risks
Network downloads are unauthenticated HTTP in the listed script, and table regeneration changes wide-character behavior globally. Missing UnicodeData.txt causes a skip/exit path rather than partial generation.

## Test/Build Signals
Build signals are the script's progress messages and successful generation of all three ctype Unicode table artifacts before compiling ctype wide-character code.
