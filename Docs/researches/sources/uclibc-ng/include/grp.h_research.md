# Research: sources/uclibc-ng/include/grp.h

## Purpose
`grp.h` declares POSIX, SVID, BSD, and GNU group database access APIs. It provides the `struct group` layout and reentrant lookup variants for `/etc/group`-style data.

## Important APIs/data structures
`struct group contains gr_name`, `gr_passwd`, `gr_gid`, `and gr_mem. APIs include stream controls setgrent`, `endgrent`, `getgrent; lookups getgrgid`, `getgrnam; reentrant forms getgrent_r`, `getgrgid_r`, `getgrnam_r`, `fgetgrent_r; file helpers fgetgrent and putgrent; and group-set helpers getgrouplist`, `setgroups`, `and initgroups. NSS_BUFLEN_GROUP` is exposed under misc mode.

## Control flow
Callers either use non-reentrant stateful iteration (`setgrent`, `repeated getgrent`, `endgrent`) or direct lookups by gid/name. Reentrant functions place parsed data in caller-supplied buffers and return a result pointer separately. Group-set helpers collect or set supplementary groups.

## Dependencies
The header includes `<features.h>`, `<bits/types.h>`, `and <stddef.h> for size_t. FILE is imported from <stdio.h> for SVID/GNU stream APIs. gid_t` is exposed for X/Open/SUS modes.

## Integration points
Login, user management, permission checks, NSS-like parsing, and init code depend on this header. It integrates with group files, supplementary group syscalls, and uClibc hidden prototypes for internal calls.

## Risks
API visibility varies significantly by feature macro. Non-reentrant functions rely on shared static state. Reentrant functions require correct buffer sizing and return conventions. `setgroups` is privileged and should remain correctly gated.

## Test/build signals
Compile tests should cover POSIX, X/Open, SVID, BSD, GNU, and misc modes. Runtime tests should parse known group entries, verify `*_r` buffer handling including `ERANGE`, iterate with set/end state, and test `getgrouplist` behavior with insufficient and sufficient buffers.
