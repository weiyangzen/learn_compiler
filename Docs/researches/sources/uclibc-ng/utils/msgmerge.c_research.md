# Research: sources/uclibc-ng/utils/msgmerge.c

## Purpose
Implements a minimal `msgmerge`-compatible utility that currently re-emits parsed PO strings rather than performing real translation/template merging.

## Important APIs/Data Structures
- `struct fiLes` tracks output, PO, POT, optional compendium, plural counter, conversion buffer, and previous PO entry type.
- `process_line_callback()` receives `po_info` records and writes escaped `msgctxt`, `msgid`, `msgid_plural`, and `msgstr` lines.
- `getbackuptype()` parses GNU-style backup policy names.

## Control Flow
`main()` parses many GNU msgmerge options, accepting or ignoring compatibility flags, opens required files, handles unimplemented `--update` by warning and returning success, then calls `process()`. `process()` initializes a `poparser` on the PO input, feeds each line, and finishes the final entry.

## Dependencies
Depends on `poparser.h`, `StringEscape.h`, stdio/stdlib/string, environment variables `SIMPLE_BACKUP_SUFFIX` and `VERSION_CONTROL`.

## Integration Points
Built with gettext utilities when libintl/libiconv are enabled. Shares parser and escaping helpers with `msgfmt`.

## Risks
The core merge behavior is not implemented: the POT input and compendium are opened but not used for matching. Some options use `set_file(1, ...)` for compendium, which opens it for writing rather than reading. `--update` only warns. Output plural indexing starts at 1 after `msgid_plural`, which may not match gettext expectations for first plural translation.

## Test/Build Signals
Tests should treat this as a compatibility stub: verify option parsing, simple PO passthrough, escaped output, plural output, `--update` warning, `/dev/null` handling, and syntax failures for missing PO/POT files.
