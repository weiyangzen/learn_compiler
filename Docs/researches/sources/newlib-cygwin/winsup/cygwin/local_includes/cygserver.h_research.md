# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/cygserver.h

## Purpose

`cygserver.h` declares the base client/server request protocol for the Cygwin service process and common request types such as version checks, shutdown, and TTY attachment. It defines the request header format and the split between Cygwin DLL client code and cygserver-side serving code.

## Important APIs and Data Structures

- `CYGWIN_SERVER_VERSION_*` constants define the expected cygserver protocol version.
- `cygserver_states` records unknown, available, and unavailable server states.
- `client_request::request_code_t` enumerates base and subsystem requests: version, shutdown, attach TTY, message queues, semaphores, shared memory, password setting, and pwd/grp lookup.
- `client_request::header_t` carries message length and either request code or error code.
- `client_request` supplies `make_request()`, `send()`, `msglen()`, `error_code()`, and server-side `handle()`/`serve()` hooks.
- `client_request_get_version`, `client_request_shutdown`, and `client_request_attach_tty` specialize the base request.
- `check_cygserver_available()` and `cygserver_init()` expose process-level cygserver setup.

## Control Flow

Client-side code constructs a typed request with a payload buffer, then calls `make_request()` to send the header and payload through a transport. Server-side code uses `client_request::handle_request()` to decode the request code, instantiate or dispatch the correct request class, invoke `serve()`, and return either data or an error code. The version request compares server values against the client constants before higher-level features rely on cygserver services.

## Dependencies

The header depends on Windows `DWORD` and `HANDLE`, transport-layer abstractions, `process_cache` on the server side, Cygwin build-mode macros such as `__INSIDE_CYGWIN__`, and subsystem request headers that use the request-code slots.

## Integration Points

This is the common protocol base for `cygserver_msg.h`, `cygserver_sem.h`, `cygserver_shm.h`, `cygserver_setpwd.h`, and `cygserver_pwdgrp.h`. It also integrates PTY/TTY attachment with cygserver and process-cache tracking.

## Risks

Header layout and request-code values are wire protocol details; incompatible changes can break old clients or servers. `msglen()` controls whether return payloads are trusted, so truncation and size mismatches are important failure modes. Conditional compilation means server-only shutdown and `serve()` implementations must not leak into client builds.

## Test and Build Signals

Build signals include successful client and server builds with opposite `__INSIDE_CYGWIN__` branches. Runtime signals include version negotiation success, graceful unavailable-server fallback, working TTY attach handle transfer, correct error propagation through request headers, and compatibility between Cygwin DLL and cygserver protocol versions.
