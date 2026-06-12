# Research: sources/yasm/frontends/yasm/genstring.py

## Purpose
`genstring.py` converts a text file into a C source fragment containing a `static const char* <name>[]` array. In this subset it is used by CMake to generate `license.c` from `COPYING`.

## Important APIs/Data Structures
The script exposes `lprint(s, f=sys.stdout, e='\n')` and `file_to_string(fout, str_name, fin_name)`. Command-line usage is `genstring.py <string> <outfile> <file>`.

## Control Flow
The main block validates exactly three arguments after the script name, opens the output file, and calls `file_to_string`. The conversion writes an auto-generated comment, starts the array declaration, iterates each input line, strips leading/trailing whitespace with `l.strip()`, escapes backslashes and double quotes, writes each line as a C string literal entry, and closes the array.

## Dependencies
It depends on Python and `sys`; `basename` is imported locally from `os.path`. It reads input using Python's default text handling.

## Integration Points
CMake frontend files invoke this script to generate a `license_msg` array included by `yasm.c`, `tasm.c`, and `vsyasm.c`. Automake uses the C implementation `genstring.c` instead.

## Risks
It strips both leading and trailing whitespace, unlike `genstring.c`, which only strips trailing whitespace. That can produce different generated license arrays between CMake and Automake builds. It does not explicitly close files or handle input open failures with custom cleanup.

## Test/Build Signals
CMake builds should generate `license.c` successfully. A useful parity test compares Python-generated and C-generated outputs for representative input containing leading spaces, tabs, quotes, and backslashes.
