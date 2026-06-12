# Research: sources/valgrind/auxprogs/valgrind-listener.c

## Purpose
`valgrind-listener.c` is a TCP log listener for Valgrind logfile data. It accepts multiple client connections and writes their incoming text to stdout with connection-count markers.

## Important APIs/Data Structures
- `M_CONNECTIONS_DEFAULT` and `M_CONNECTIONS_MAX` bound concurrent clients.
- `conn_fd` stores active connection descriptors; `conn_pollfd` is a parallel polling array.
- `set_nonblocking()` and `set_blocking()` toggle socket mode.
- `read_from_sd()` drains available bytes from a client and reports whether the connection remains open.
- `copyout()` writes received bytes and prefixes lines with the current connection count.

## Control Flow
`main()` parses `--exit-at-zero`, `--max-connect`, and an optional port, allocates connection arrays, opens a listening socket with `SO_REUSEADDR`, and loops forever. Each loop sleeps briefly, accepts all pending new connections, polls active client descriptors, copies any readable data to stdout, closes disconnected clients, and optionally exits once the connection count returns to zero.

## Dependencies
It depends on Valgrind core headers for defaults and bug-report text, POSIX sockets, `poll`, `fcntl`, signals, time, and libc I/O. The default port comes from `VG_CLO_DEFAULT_LOGPORT`.

## Integration Points
Valgrind can send log output to a socket; this program is the matching standalone receiver. It is useful for collecting interleaved logs from multiple Valgrind-run processes.

## Risks
- Output prefixes use the current total connection count rather than a stable per-client ID.
- The listener exits on exceeding `--max-connect` rather than refusing only the extra client.
- Short sleep/poll looping is simple but not optimized for high throughput.
- `read_from_sd()` treats any nonpositive read as close in the first blocking read.

## Test/Build Signals
Signals are successful compilation, startup/exited banners, `CONNECT` and `DISCONNECT` separators, copied log text, and correct `--exit-at-zero` behavior after clients close.
