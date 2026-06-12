# Research: sources/make/src/ar.c

## Purpose
Implements GNU Make's high-level handling of archive-member targets such as `libfoo.a(bar.o)`.

## Important APIs/data structures
Exports `ar_name`, `ar_parse_name`, `ar_member_date`, `ar_touch`, and `ar_glob`.  Internal pieces include `ar_member_date_1`, `struct ar_glob_state`, `ar_glob_match`, and `ar_glob_pattern_p`.

## Control flow
`ar_name` recognizes valid archive-member syntax and rejects nested member syntax.  `ar_parse_name` splits archive and member into one allocated string.  `ar_member_date` primes the archive file timestamp cache then scans members for a matching date.  `ar_touch` delegates to `ar_member_touch` and maps return codes to diagnostics.  `ar_glob` scans archive members with `fnmatch`, builds a `nameseq` chain, sorts names, and handles VMS suffix quirks.

## Dependencies
Depends on `makeint.h`, `dep.h`, `filedef.h`, `fnmatch`, `intprops`, `ar_scan`, `ar_name_equal`, `ar_member_touch`, file database helpers, string cache helpers, and platform macros such as `NO_ARCHIVES` and `MK_OS_VMS`.

## Integration points
Connects parsed makefile targets/prerequisites to archive scanning and timestamp logic so GNU Make can decide whether archive members are up to date.

## Risks
Archive syntax is special and easy to misparse.  Timestamp caching must account for archive file mtime changes caused by member updates.  VMS member-name suffix handling diverges from Unix archive behavior.

## Test/build signals
Archive-member regression tests should cover recognition, date lookup, touching existing/missing members, wildcard member expansion, sorting, and diagnostics for invalid archives.
