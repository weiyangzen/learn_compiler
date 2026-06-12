# Research: sources/rust/library/std/src/sys/pal/windows/winsock.rs

## Purpose

This file manages initialization and error conversion for the Windows Sockets API. It ensures `WSAStartup` is called before socket operations and provides helpers matching std's network error conventions.

## Important APIs/Data Structures

Important items are the `WSA_STARTED` atomic flag, `startup`, `wsa_startup`, `cleanup`, `last_error`, `IsMinusOne`, `cvt`, `cvt_gai`, and `cvt_r`.

## Control Flow

`startup` checks `WSA_STARTED` with relaxed ordering and calls the cold `wsa_startup` path if needed. `wsa_startup` calls `WSAStartup(2.2)`, asserts success, and uses an atomic swap to handle races; racing callers undo their extra startup with `WSACleanup`. `cleanup` intentionally does nothing because process exit reclaims Winsock state.

## Dependencies

The file depends on Windows socket C bindings, atomics, `WSADATA`, `WSAStartup`, `WSACleanup`, `WSAGetLastError`, and `io::Error`.

## Integration Points

Windows networking code calls `startup` before socket API use and uses `cvt`, `cvt_gai`, or `cvt_r` to translate socket error sentinels into `io::Result`.

## Risks

The code asserts that `WSAStartup` succeeds, so startup failure aborts the operation rather than returning a recoverable error. Error conversion must be used immediately after the failing socket call because later socket calls can overwrite the Winsock error.

## Test/Build Signals

Build signals are Windows network builds. Runtime tests should cover concurrent startup, idempotent socket creation after startup, `SOCKET_ERROR` conversion, `getaddrinfo` error conversion, and process-exit cleanup assumptions.
