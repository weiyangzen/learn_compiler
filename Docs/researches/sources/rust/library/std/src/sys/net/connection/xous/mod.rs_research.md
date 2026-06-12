# Research: sources/rust/library/std/src/sys/net/connection/xous/mod.rs

## Purpose
Assembles the Xous networking backend and defines the shared IPC buffer and error wire formats used by the TCP, UDP, and DNS submodules.

## Important APIs/Data Structures
The module declares `dns`, `tcpstream`, `tcplistener`, and `udp`, re-exporting `TcpStream`, `TcpListener`, `UdpSocket`, and `lookup_host`. `NetError` mirrors the Xous net server ABI. `ConnectRequest`, `SendData`, `ReceiveData`, and `GetAddress` are 4096-byte aligned buffers used for memory lending IPC.

## Control Flow
This file has no runtime logic beyond module wiring. Control flow is in the submodules that fill the aligned buffers and lend them to the Xous services.

## Dependencies
Depends on the Xous target service ABI by name and shape. The comment states `NetError` must stay synchronized with `net/src/api.rs`.

## Integration Points
Selected as the platform connection backend for Xous. Its buffer structs are imported by TCP listener, TCP stream, UDP, and DNS code, so ABI changes here affect all Xous networking.

## Risks
Manual wire ABI synchronization is fragile. Reordering `NetError` or changing buffer size/alignment breaks communication with the net server without local type-system help. Because the structs are private or pub only within this module surface, downstream code assumes exact byte layouts.

## Test/Build Signals
Build catches module exports. Runtime integration requires Xous net and DNS server IPC tests across connect, listen, accept, send, receive, and lookup operations.
