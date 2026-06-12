# Research: sources/newlib-cygwin/winsup/cygserver/pwdgrp.cc

## Purpose
`pwdgrp.cc` serves cygserver requests for passwd and group lookup data. It lets clients ask the server to resolve user or group records by SID, name, or numeric ID and returns a compact colon-separated record string.

## Important APIs/Data Structures
The key class is `client_request_pwdgrp`, with `pwd_serve`, `grp_serve`, and `serve`. `_parameters.in` carries a lookup type, a `group` selector, and a union argument. `_parameters.out.line` carries the serialized passwd/group line.

## Control Flow
`serve` validates that the request body is large enough to include the discriminator and at most the full input struct. It clears error state, then calls `grp_serve` or `pwd_serve`. The passwd path uses `CW_GETPWSID`, `getpwnam`, or `getpwuid`; the group path uses `CW_GETGRSID`, `getgrnam`, or `getgrgid`. On success it formats a line with `snprintf` and sets `msglen` to include the terminating NUL. On failure it logs the failed SID/name/ID where possible, clears the output line, sets `ENOENT`, and sends no body.

## Dependencies
The file depends on C library account APIs, `sys/cygwin.h` internal calls, `cygserver_pwdgrp.h`, and Windows SDDL conversion helpers for SID logging.

## Integration Points
`client_request::handle_request` dispatches `CYGSERVER_REQUEST_PWDGRP` here. The server-side lookup can centralize account resolution for clients that need Cygwin user/group records.

## Risks
The serialized format omits group members and relies on buffer size in the request header definition. Returning `msglen(0)` on failure means callers must inspect error code, not just parse an empty line. Lookup behavior depends on the server process account and current Cygwin account configuration.

## Test/Build Signals
Signals include successful name, UID/GID, and SID lookups for users and groups, plus `ENOENT` behavior for nonexistent principals. Build coverage requires `sddl.h` and the cygserver outside-DLL environment.
