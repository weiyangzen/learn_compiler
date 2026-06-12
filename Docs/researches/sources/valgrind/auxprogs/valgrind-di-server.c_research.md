# Research: sources/valgrind/auxprogs/valgrind-di-server.c

## Purpose
`valgrind-di-server.c` implements a simple TCP debuginfo server for Valgrind. Clients can open a file, request compressed byte ranges, and compute `.gnu_debuglink` CRCs through a small framed protocol.

## Important APIs/Data Structures
- `ConnState` tracks per-connection socket, open file descriptor, file size, session ID, and transfer statistics.
- `Frame` stores protocol frame bytes; frame tags include `VERS`, `OPEN`, `READ`, `CRC3`, `VEOK`, `OPOK`, `RDOK`, `CROK`, and `FAIL`.
- Little-endian helpers read/write 32-bit and 64-bit protocol fields.
- `adler32()` validates framed messages; `calc_gnu_debuglink_crc32()` computes debuglink CRCs.
- `handle_transaction()` is the core request/response state machine.

## Control Flow
`main()` parses `--exit-at-zero`, `--max-connect`, and an optional port, allocates connection state, creates a listening TCP socket, accepts clients, assigns session IDs, enables `TCP_NODELAY`, and polls active sockets. `handle_transaction()` reads an 8-byte checksum/length header, validates frame data, handles version/open/read/CRC requests, compresses `READ` data with minilzo for `RDOK`, writes a checksummed response, and cleans up on client close or protocol failure.

## Dependencies
It depends on Valgrind core headers for basic types and defaults, POSIX sockets/poll/fcntl/stat/pread, TCP headers, and `coregrind/m_debuginfo/minilzo.h`. Build comments show manual host builds requiring architecture macros such as `VGO_linux` and `VGA_amd64`.

## Integration Points
The server pairs with Valgrind debuginfo client logic in coregrind, allowing debug image bytes to be served remotely or out-of-process. The protocol and duplicated helper code must stay compatible with `coregrind/m_debuginfo/image.c`.

## Risks
- File reads use `pread()` with comments noting incomplete short-read handling.
- The `CRC3` request lacks session-ID validation.
- `clo_serverpath` exists but filenames are opened directly in the current process context.
- Frame length is capped at 4 MB, but memory allocation and compression still depend on untrusted client request sizes.
- The file comments explicitly call the implementation messy and duplicated with the client.

## Test/Build Signals
Signals include successful manual compilation for the host, server startup banner, accepted connections, successful `OPEN` messages with session IDs, `RDOK` transfer statistics on close, and matching CRC/read behavior from the Valgrind debuginfo client.
