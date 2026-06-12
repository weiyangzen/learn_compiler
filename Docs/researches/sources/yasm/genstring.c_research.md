# Research: sources/yasm/genstring.c

## Purpose
`genstring.c` is a build-time utility that converts one or more text files into a C source fragment containing a static string-array declaration. In this subset it generates `license.c` for Automake builds.

## Important APIs/Data Structures
The executable interface is `genstring <string> <outfile> <file> [<file> ...]`. It uses `MAXLINE` as a 1024-byte input buffer, `FILE *in/out`, and command-line arguments for the array name, output path, and input paths.

## Control Flow
`main` validates argument count, opens the output file, allocates a line buffer, writes a generated-file comment and array header, then loops over each input file. For each line it strips trailing spaces, tabs, and newlines, escapes backslashes and double quotes, writes the line as a C string literal, and closes the file. On input-open failure it closes and removes the output file.

## Dependencies
It depends on standard C library headers `stdio.h`, `stdlib.h`, and `string.h`. It is compiled with the build-system compiler, not necessarily the host compiler, through Automake rules.

## Integration Points
`frontends/yasm/Makefile.inc` builds this utility and uses it to create `license.c`, which is included by frontend sources. It is the Automake counterpart to `frontends/yasm/genstring.py`.

## Risks
Lines longer than 1023 characters are split silently across output string entries. It does not check `malloc` or all write errors. Behavior differs from `genstring.py` because this implementation preserves leading whitespace and accepts multiple input files.

## Test/Build Signals
`make genstring` and generation of `license.c` are direct build signals. Unit-style checks should include quotes, backslashes, leading whitespace, trailing whitespace, multiple input files, missing input files, and long lines.
