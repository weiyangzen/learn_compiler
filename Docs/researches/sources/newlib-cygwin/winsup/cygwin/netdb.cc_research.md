# Research: sources/newlib-cygwin/winsup/cygwin/netdb.cc

## Purpose

`netdb.cc` implements sequential network database iteration for Cygwin's protocol and service databases. It reads Windows system `drivers\etc\protocol` and `drivers\etc\services`, parses lines into POSIX `protoent` and `servent` structures, and exports Cygwin-prefixed `set*ent`, `get*ent`, and `end*ent` functions.

## Important APIs and Data Structures

- File open helpers: `open_system_file`, `open_protocol_file`, and `open_services_file`.
- Parsing helpers: `get_entire_line`, `parse_alias_list`, `parse_services_line`, and `parse_protocol_line`.
- Service state: `svc_file`, `svc_read_pos`, and `current_servent`.
- Protocol state: `proto_file`, `proto_read_pos`, and `current_protoent`.
- Exported APIs: `cygwin_setservent`, `cygwin_getservent`, `cygwin_endservent`, `cygwin_setprotoent`, `cygwin_getprotoent`, and `cygwin_endprotoent`.

## Control Flow

`open_system_file` builds a path under `windows_system_directory\drivers\etc\`, marks `user_shared->warned_msdos`, and opens the selected text file. `get_entire_line` reads a full logical line using 1024-byte fragments and returns a heap-allocated concatenation.

Service parsing strips comments, tokenizes name and `port/protocol`, stores the port in network byte order with `htons`, duplicates the protocol string, builds a NULL-terminated alias vector, and returns one populated `servent`. Protocol parsing similarly strips comments, tokenizes name and numeric protocol value, duplicates aliases, and returns one `protoent`.

The `set*ent` calls reset state, optionally keep the backing file open when `stay_open` is true, and free the current result. The `get*ent` calls use the persistent file if open; otherwise they reopen the file, seek to the saved offset, parse one entry, save the new offset, and close. The `end*ent` calls close persistent files and clear cached structures.

## Dependencies

This file depends on Cygwin runtime headers, standard C file and allocation routines, `<netdb.h>`, `shared_info.h`, `windows_system_directory`, `sys_wcstombs`, `user_shared`, `htons`, and Cygwin logging macros.

## Integration Points

- Lookup wrappers in `net.cc` cover `getservbyname`, `getservbyport`, and protocol lookup; this file covers sequential iteration semantics.
- Parsed result structures point to heap allocations owned by static `current_*` objects and are invalidated by the next call or `end*ent`.
- Windows system database files are treated as authoritative for sequential service/protocol enumeration.

## Risks

- The parser assumes syntactically valid `port/protocol` and numeric protocol fields; malformed lines can dereference missing tokens or produce incorrect values.
- Static global state makes these legacy iteration APIs non-reentrant and thread-sensitive.
- `get_entire_line` allocates fragments before checking EOF and relies on successful `malloc`/`calloc`; allocation failures are not explicitly handled.
- Returned pointers are invalidated by later calls, matching legacy behavior but easy for callers to misuse.

## Test and Build Signals

- Build signals include availability of `windows_system_directory`, `user_shared`, and Cygwin-prefixed exported symbol mappings.
- Runtime tests should cover comments, blank lines, long lines, aliases, `stay_open` and non-`stay_open` iteration, end/reset behavior, missing database files, and malformed database entries.
