# Research: sources/newlib-cygwin/winsup/cygserver/transport_pipes.h

## Purpose
`transport_pipes.h` declares the named-pipe implementation of cygserver's transport abstraction. It defines the pipe name format and the concrete class used by the transport factory.

## Important APIs/Data Structures
The header defines `PIPE_NAME_PREFIX` and `PIPE_NAME_SUFFIX`. `transport_layer_pipes` derives from `transport_layer_base` and declares server methods `listen` and `accept`, common `close`, `read`, `write`, and `connect`, plus server-side `impersonate_client` and `revert_to_self`. It stores the pipe name buffer, pipe handle, endpoint role flags, and a private accepted-endpoint constructor.

## Control Flow
Default construction creates an unconnected client/listener object with a computed pipe name. Server `accept` constructs accepted endpoint objects through the private `HANDLE` constructor. Destruction closes any open handle.

## Dependencies
The header depends on `transport.h`, Win32 `HANDLE`, and wide-character string support in the implementation.

## Integration Points
The class is instantiated by `create_server_transport` and used by both Cygwin DLL clients and the standalone cygserver executable.

## Risks
The fixed `_pipe_name[40]` buffer assumes the instance-key length and prefix/suffix remain within bounds. Role flags are relied on by assertions and close/impersonation behavior, so constructor invariants matter.

## Test/Build Signals
Compilation validates interface conformance. Runtime signals include pipe name creation for the active Cygwin installation key and correct behavior for listener, accepted server endpoint, and client endpoint roles.
