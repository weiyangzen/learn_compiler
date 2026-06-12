# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/cygserver_pwdgrp.h

## Purpose

`cygserver_pwdgrp.h` declares a cygserver request for fetching passwd or group database lines. It lets Cygwin clients ask the server-side cache for account information by SID, name, or numeric ID.

## Important APIs and Data Structures

- `client_request_pwdgrp` derives from `client_request` and uses request code `CYGSERVER_REQUEST_PWDGRP`.
- `_pwdgrp_in_t` records whether the request is for a group, the `fetch_user_arg_type_t`, and a union containing a SID byte buffer, name, or numeric ID.
- The output payload contains a single `line[1024]` text record.
- Client-side construction accepts `fetch_user_arg_t &arg` and a `bool group`.
- Server-side `pwd_serve()` and `grp_serve()` handle passwd and group lookup paths.

## Control Flow

Client code packages a lookup argument and group/passwd selector into `client_request_pwdgrp`, sends the request, then reads `line()` if the response has a nonzero message length. Server dispatch calls either `pwd_serve()` or `grp_serve()` to produce a serialized database line in the output buffer.

## Dependencies

The header depends on `cygserver.h`, `userinfo.h`, `fetch_user_arg_t`, `fetch_user_arg_type_t`, Windows account-name length constants such as `UNLEN`, and server transport/process-cache classes.

## Integration Points

It connects Cygwin's NSS/password/group lookup machinery and cygheap pwd/grp cache state with cygserver-side account caching. The resulting lines feed passwd/group parsers rather than exposing structured account objects directly.

## Risks

The fixed 1024-byte line buffer can truncate unusually large account records if server code does not guard lengths. SID storage is fixed at 40 bytes, so assumptions about SID maximum size must remain valid. Cache freshness and distinction between passwd and group requests affect user-visible identity resolution.

## Test and Build Signals

Build signals include successful compilation with `userinfo.h` and both client/server branches. Runtime signals include correct lookup by name, ID, and SID; proper handling of missing accounts; cache behavior consistent with NSS settings; and no malformed passwd/group lines returned to clients.
