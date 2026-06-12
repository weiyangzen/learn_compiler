# Research: sources/newlib-cygwin/winsup/cygserver/client.cc

## Purpose
`client.cc` implements the common cygserver request protocol for both client-side Cygwin DLL callers and server-side request dispatch. It serializes request headers and bodies over the active transport, checks server version compatibility, and constructs server-side request subclasses from incoming request codes.

## Important APIs/Data Structures
The key type is `client_request`, with `header_t` carrying `request_code`, `msglen`, and error state. The file defines `client_request_get_version`, `client_request_attach_tty` behavior, `client_request::send`, `handle_request`, `handle`, and `make_request`. It also owns global `cygserver_running`, inherited by child processes inside Cygwin.

## Control Flow
Clients create request objects with a request code and optional buffer. `send` writes the header, writes a request body if present, then reads the reply header and body, validating buffer availability and size. On the server side, `handle_request` reads the header, switches on the request code, creates the matching request subclass, assigns the message length, and delegates to `handle`. `handle` reads the body, clears the error code field, calls `serve`, then writes the reply header and body. Inside Cygwin, `make_request` lazily calls `cygserver_init`, skips repeated attempts after `CYGSERVER_UNAVAIL`, connects transport, and sends.

## Dependencies
The file includes request-specific headers for message queues, semaphores, shared memory, password storage, and account lookups. It depends on `transport_layer_base`, `cygserver.h`, errno/logging helpers, and conditional build modes `__OUTSIDE_CYGWIN__` and `__INSIDE_CYGWIN__`.

## Integration Points
Every cygserver operation goes through this request envelope. `cygserver.cc` queues accepted connections into `client_request::handle_request`, while Cygwin DLL syscall wrappers call `make_request`.

## Risks
Malformed packets usually drop the connection instead of returning a structured error. Partial read/write handling assumes errno is meaningful. Version compatibility accepts older minor server versions but requires exact major/API match, so API changes must update version constants carefully.

## Test/Build Signals
Useful signals include successful cygserver version negotiation, request dispatch for each request code, and negative tests for body length, buffer too small, and unavailable server paths.
