# Research: sources/newlib-cygwin/winsup/utils/gencat.c

## Purpose

`gencat.c` implements a message catalog generator derived from NetBSD. It reads one or more message source files, updates an existing catalog when present, and writes a binary catalog in the `_NLS_PRIVATE` layout used by `catgets`-style localization.

## Important APIs and Data Structures

Message sets are stored in sorted linked lists using BSD `sys/queue.h` macros. `_setT` holds a numeric set ID and a list of `_msgT` messages; `_msgT` holds a numeric message ID and allocated string. The binary catalog format uses private `nl_types.h` structures: `_nls_cat_hdr`, `_nls_set_hdr`, and `_nls_msg_hdr`.

Parsing helpers include `get_line`, `wskip`, `cskip`, and `getmsg`. Catalog operations are split into `MCParse`, `MCReadCat`, `MCWriteCat`, `MCAddSet`, `MCAddMsg`, `MCDelSet`, and `MCDelMsg`.

## Control Flow

`main` opens the output catalog, reading existing contents with `MCReadCat` when updating an existing file. It then parses stdin or each message file through `MCParse`, truncates an existing output catalog if needed, and writes the final catalog with `MCWriteCat`.

`MCParse` interprets `$set`, `$delset`, `$quote`, blank/comment-like directives, message IDs, message deletions, and message additions. If no set is selected before the first message, it creates the default `NL_SETD` set. `getmsg` handles quoted strings, escaped newlines, standard C-style escapes, and octal escapes.

`MCReadCat` validates magic, offsets, ordering, and bounds, converts multi-byte fields from network order, and reconstructs the in-memory sorted lists. `MCWriteCat` counts sets/messages/string bytes, builds one contiguous external representation, converts headers to network byte order, and writes it.

## Dependencies

The file depends on NetBSD-style private NLS definitions, `sys/queue.h`, POSIX file APIs, byte-order conversion through `htonl` and `ntohl`, and `err`/`errx` diagnostics. It also uses limits such as `NL_SETMAX`, `NL_MSGMAX`, and `NL_SETD`.

## Integration Points

The binary output integrates with the runtime message catalog reader used by Cygwin/Newlib. Because existing catalogs can be updated in place, `MCReadCat` and `MCWriteCat` must remain format-compatible with the NLS runtime structures.

## Risks

The parser is permissive in places, warning and continuing for malformed quote or escape cases. It keeps all catalog contents in memory, so extremely large catalogs can stress allocation. `MCWriteCat` does not verify partial `write` results. Correctness depends on preserving sorted set and message order because the reader validates monotonic IDs.

## Test and Build Signals

Build validation requires `_NLS_PRIVATE` catalog structures to be available. Behavioral tests should cover creating a new catalog, updating an existing catalog, default set creation, `$delset`, message deletion by ID, quoted messages, escaped newlines, octal escapes, corrupt catalog rejection, and round-tripping through a `catgets` consumer.
