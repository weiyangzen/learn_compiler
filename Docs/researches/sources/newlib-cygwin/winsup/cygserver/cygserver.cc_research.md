# Research: sources/newlib-cygwin/winsup/cygserver/cygserver.cc

## Purpose
`cygserver.cc` is the cygserver daemon entry point and request scheduler. It parses daemon options, loads tunables, initializes IPC support, opens the transport listener, starts request and process-cache queues, handles shutdown, and implements server-side handlers for version, shutdown, and TTY attach requests.

## Important APIs/Data Structures
Important routines include `setup_privileges`, `check_and_dup_handle`, `client_request_attach_tty::serve`, `client_request_get_version::serve`, `client_request_shutdown::serve`, `server_request`, `server_submission_loop`, and `main`. `access_mapping` maps generic access to read/write handle rights for `AccessCheck`.

## Control Flow
Startup opens logging defaults, initializes security, parses options, handles `--shutdown` by sending a shutdown request, installs signal handlers, loads tunables, and chooses defaults for cleanup, request, and process cache sizes. It enables message queues, shared memory, and semaphores unless disabled by CLI or config. It raises privileges, calls `ipcinit`, creates a `threaded_queue`, creates the named-pipe transport, starts `process_cache` and request queue, then pauses until signal/shutdown or queue failure. Shutdown first asks IPC modules whether unload is safe; if dependent processes remain, it ignores the shutdown request and resumes.

## Dependencies
The file depends on Win32 security APIs, Cygwin version headers, cygserver tunables/logging, `process_cache`, `threaded_queue`, `transport_layer_base`, and System V IPC initialization/unload hooks.

## Integration Points
Accepted transport connections are wrapped in `server_request` objects and dispatched through `client_request::handle_request`. TTY attach requests duplicate pipe handles between client processes after impersonating the caller and verifying access.

## Risks
The accept loop cannot be gracefully interrupted and may be terminated by queue shutdown. Handle duplication is security-sensitive and depends on correct impersonation and generic access mapping. IPC shutdown can be deferred indefinitely while dependent processes remain.

## Test/Build Signals
Build requires the outside-Cygwin cygserver target. Runtime signals include daemon startup, `--shutdown`, version requests, TTY attach handle duplication, disabled IPC feature flags, and config tunable parsing.
