# Research: sources/musl/src/passwd/nscd_query.c

## Purpose
Implements `nscd_query.c` as part of the musl passwd/group/shadow account database surface, with behavior inferred from its listed source only. The source is 115 lines and belongs to the `passwd` portion of the requested subset.

## Important APIs/data structures
- No separately parsed public function definition was detected; behavior is provided through declarations, constants, aliases, or compact wrapper code in this file.
- Data structures declared or shaped here: `msghdr`.
- ABI/error constants referenced: `AF_UNIX`.

## Control flow
- Control flow includes about 15 visible branch/loop constructs, 7 returns, and 6 `goto` edges, so error exits and cleanup paths are part of the core behavior.

## Dependencies
- Included headers: `<sys/socket.h>`, `<byteswap.h>`, `<unistd.h>`, `<stdio.h>`, `<string.h>`, `<errno.h>`, `<limits.h>`, `"nscd.h"`.
- Observable helper/library calls: `memset`, `strlen`, `close`, `fopen`, `fclose`, `connect`.
- I/O or kernel-facing calls present: `close`, `fopen`, `fclose`, `socket`, `connect`.

## Integration points
- Calls other symbols in this listed subset such as `sendmsg` from `sources/musl/src/network/sendmsg.c`, `socket` from `sources/musl/src/network/socket.c`.
- Integrates with libc account database APIs and callers expecting `/etc/passwd`, `/etc/group`, `/etc/shadow`, and optional nscd-compatible behavior.

## Risks
- Account database behavior depends on exact line parsing, reentrant buffer sizing, NSS/nscd fallback semantics, and preserving errno/reporting contracts.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/passwd/nscd_query.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`AF_UNIX`) through success and failure cases.
- Runtime signal: database tests should include valid lines, malformed lines, small caller buffers, missing records, and static-vs-reentrant API behavior.
