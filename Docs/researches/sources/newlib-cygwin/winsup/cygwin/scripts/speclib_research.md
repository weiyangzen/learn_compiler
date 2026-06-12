# Research: sources/newlib-cygwin/winsup/cygwin/scripts/speclib

## Purpose
This Perl script builds a specialized import/static archive containing only members from a larger DLL import library whose text symbols match symbols referenced by selected object files. It can invert selection and exclude symbols by regex, then adds dummy import metadata so libtool recognizes the result as an import library.

## Important APIs/Data Structures
- Options: `--exclude`, `--static`, `--v`/inverse, `--cpu`, `--ar`, `--as`, `--nm`, `--objcopy`.
- `%match_syms` records text symbols found outside the source import library.
- `%extract` records archive members to extract from the input library.
- `$iname` is the generated `_dll_iname` symbol for dummy `.idata$7`.

## Control Flow
The script runs `nm` across object inputs and the input library. It records referenced text symbols from non-library files, detects the DLL name from `_dll_iname`, and selects library members whose text symbol is present or absent depending on inverse mode. It extracts selected members into a temp directory, assembles a dummy `.idata$7` object naming the DLL, optionally enables deterministic archive mode, and writes the output archive.

## Dependencies
It depends on Perl, `Getopt::Long`, `File::Temp`, `File::Basename`, `File::Spec`, and external `nm`, `ar`, `as`, and `objcopy`. The symbol parser assumes GNU-like `nm -Apg --defined-only` output.

## Integration Points
The output archive is used by Cygwin build/link steps that need a narrowed import library matching a particular set of object references. The dummy `.idata` entry is specifically for libtool import-library recognition.

## Risks
The declared `dllname` subroutine is not defined in this file, though it also appears unused. Regex-based symbol parsing and exclude patterns can over- or under-select members. If no symbols match, the script dies. The `--static` and `--cpu` options are parsed but not meaningfully used here.

## Test/Build Signals
Signals include successful archive extraction/creation, expected member list under normal and inverse selection, correct dummy `_dll_iname` section, deterministic archive mode with `SOURCE_DATE_EPOCH`, and libtool accepting the generated library.
