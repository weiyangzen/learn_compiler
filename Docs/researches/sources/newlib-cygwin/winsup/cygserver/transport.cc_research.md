# Research: sources/newlib-cygwin/winsup/cygserver/transport.cc

## Purpose
`transport.cc` provides the factory and base-class defaults for cygserver transport. The active transport implementation is named pipes, returned by `create_server_transport`.

## Important APIs/Data Structures
The file defines `create_server_transport`, default outside-Cygwin `transport_layer_base::impersonate_client`, `revert_to_self`, and the virtual destructor. The factory returns `new transport_layer_pipes`.

## Control Flow
Client and server code call `create_server_transport` without knowing the concrete transport. In builds where a concrete transport does not override impersonation, the base methods return true. The destructor is empty but virtual to make deleting through `transport_layer_base *` safe.

## Dependencies
The file conditionally includes `woutsup.h` outside the DLL or `winsup.h` inside it. It includes `transport.h` and `transport_pipes.h`.

## Integration Points
`client_request::make_request` and `cygserver.cc` both use the factory. Named-pipe impersonation is supplied by `transport_pipes.cc` on the server side.

## Risks
The factory hard-codes named pipes; adding another transport requires changing this point. Base impersonation returning true is safe only for transports where impersonation is unnecessary or implemented elsewhere.

## Test/Build Signals
Build coverage verifies both inside and outside Cygwin conditional modes. Runtime validation is any successful cygserver connection over the default pipe transport.
