# Research: sources/make/src/arscan.c

## Purpose
Implements low-level archive scanning and member timestamp updating for GNU Make.

## Important APIs/data structures
Exports `ar_scan`, `ar_name_equal`, and on non-VMS `ar_member_touch`.  Internal helpers include VMS callbacks/time conversion, `parse_int`, `ar_member_pos`, and optional `TEST` driver routines.

## Control flow
On VMS, `ar_scan` uses librarian routines to iterate modules and call the supplied member callback with VMS-derived name/date data.  On other platforms it opens the archive, validates the magic/header format, iterates member headers, resolves GNU/BSD long-name tables, parses numeric fields safely, calls the callback, and advances to the next member with alignment.  `ar_member_touch` locates a member header and rewrites its date field to the archive file mtime.

## Dependencies
Depends on `makeint.h`, file I/O helpers (`readbuf`, `writebuf`, `EINTRLOOP`), platform archive headers or Windows image archive definitions, `intprops`, `output.h`, VMS librarian APIs when enabled, and archive-format macros such as `SARMAG`, `AIAMAG`, and `ARFMAG`.

## Integration points
Serves `ar.c` and GNU Make's archive-member target logic by providing a callback-based scanner independent of the higher-level file database.

## Risks
Archive formats vary widely: AIX big archives, GNU long-name maps, BSD `#1/` long names, Windows libraries, Xenix, z/OS/Android/BeOS fallbacks, and VMS libraries all have distinct parsing paths.  Numeric overflow and malformed archives intentionally fatal or return `-2`; callback early returns must close descriptors correctly.

## Test/build signals
Unit-style `TEST` builds can list archive members.  Regression tests should cover valid and invalid archives, long member names, truncated-name matching, member timestamp updates, missing archives, and platform-specific archive formats where available.
