# Research: sources/uclibc-ng/extra/scripts/relinfo.pl

## Purpose
This Perl utility reports relocation statistics for ELF objects, including total relocations, relative relocations, PLT entries, local PLT entries, and prelink user counts.

## Important APIs/Data Structures
For each argument it tracks `relent`, `relsz`, `relcount`, `pltrelsz`, `extplt`, `and users. It parses eu-readelf -d dynamic tags and eu-readelf -r` relocation entries.

## Control Flow
For every input file, the script resolves its full path with `readlink -f`, reads dynamic section metrics, counts external jump slots excluding `.gnu.conflict`, optionally counts prelink users, then prints a one-line summary.

## Dependencies
It depends on Perl, `readlink`, `eu-readelf`, `sed`, `fgrep`, `and optionally /usr/sbin/prelink`.

## Integration Points
This is an optimization/diagnostic helper for shared library relocation behavior in uClibc builds.

## Risks
It shells out with filenames interpolated into commands, so unusual filenames can break parsing. It assumes eu-readelf output formats and relocation names.

## Test/Build Signals
Running against a built shared object should print a summary like `<file>: N relocations, M relative (...)`.
