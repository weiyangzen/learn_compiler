# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/_ucred.h

## Purpose
Defines the credential structure used for peer credential socket APIs.

## Important APIs/Data Structures
`struct ucred` contains `pid_t pid`, `uid_t uid`, and `gid_t gid`.

## Control Flow
There is no runtime control flow.

## Dependencies
It includes `<sys/types.h>` for `pid_t`, `uid_t`, and `gid_t`.

## Integration Points
Socket credential options such as `SO_PEERCRED` and `SO_PASSCRED` can expose or consume this structure through higher-level socket headers.

## Risks
The structure layout is ABI-visible. Field order and type widths must remain compatible with applications and socket implementation code.

## Test/Build Signals
Compile tests should include the header and access all fields. Runtime socket credential tests should verify pid, uid, and gid values returned through credential APIs.
