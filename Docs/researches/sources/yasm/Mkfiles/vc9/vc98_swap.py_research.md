# Research: sources/yasm/Mkfiles/vc9/vc98_swap.py

## Purpose
This Python 2 script toggles Visual Studio 2008 project/solution files in `Mkfiles/vc9` to Visual Studio 2005 format and back.

## Important APIs/Data Structures
Important constants are `l05`, `l08`, `l09`, and `l10`. Functions `vcproj_convert` and `sln_convert` rewrite version strings in `.vcproj` and `.sln` files using `fileinput` in-place editing.

## Control Flow
If the current working directory ends with `Mkfiles\vc9`, it recursively walks files, converting solution headers and project `Version` attributes between VC8 and VC9 formats. Otherwise it prints an error message.

## Dependencies
Depends on Python 2 syntax, `os.walk`, `fileinput`, and Windows path suffix assumptions.

## Integration Points
Supports the legacy workflow documented in `readme.vc9.txt` for users needing Visual Studio 2005 project files from VC9 files.

## Risks
It edits files in place recursively and should only be run in the intended directory. Python 2 print syntax will fail under Python 3. The path check uses backslashes and may not work on non-Windows paths.

## Test/Build Signals
The signal is changed `.sln` and `.vcproj` version strings; source control diffs are the best verification after running it.
