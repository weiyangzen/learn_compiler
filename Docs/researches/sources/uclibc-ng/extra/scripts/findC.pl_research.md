# Research: sources/uclibc-ng/extra/scripts/findC.pl

## Purpose
This Perl script scans the source tree for first copyright lines and emits Debian copyright-format blocks grouped by identical copyright text.

## Important APIs/Data Structures
It uses `File::Find` to collect files, reads each file until a line matching `[Cc]opyright `, normalizes leading comment markers, and accumulates hashes with `file` and `raw`. Grouped output entries contain `Files:` and `Copyright:`/`License:` fields.

## Control Flow
The script builds a fixed Debian-format header, traverses `./`, extracts one copyright line per regular file, sorts by raw copyright text, groups identical values, and prints grouped records.

## Dependencies
It depends on Perl, `File::Find`, `IO::Dir`, `and readable tree files. Encode::Guess is imported but not materially used because $encoding` is reset to an empty string.

## Integration Points
This is packaging/compliance support for uClibc-ng source distributions rather than build-critical code.

## Risks
It captures only the first matching copyright line per file, so multi-holder or later license notices can be missed. It hardcodes LGPL 2.1 in output even for files with other licenses.

## Test/Build Signals
Running it from the source root should print Debian-format copyright data. Warnings or dies identify unreadable files.
