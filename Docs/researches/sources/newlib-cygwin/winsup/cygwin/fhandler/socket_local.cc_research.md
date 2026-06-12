# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/socket_local.cc

## Purpose

`socket_local.cc` implements Cygwin's legacy AF_LOCAL socket handler on top of loopback AF_INET Winsock sockets plus filesystem socket marker files. It provides Unix-domain-like stream and datagram behavior, socket file metadata operations, pathname-to-loopback endpoint lookup, and a credential/secret handshake for peer identity.

## Important APIs/Data Structures

- `fhandler_socket_local` derives from the Winsock socket handler and stores local and peer `sun_path` strings, AF_LOCAL credential fields, a per-socket secret, and state flags such as `no_getpeereid`.
- `get_inet_addr_local()` converts a `sockaddr_un` or generated abstract datagram peer name into a loopback `sockaddr_in`, validates the socket marker file, extracts type and secret, and handles temporary sharing violations while bind is still creating the file.
- `adjust_socket_file_mode()` preserves readability when write bits are set, because clients must read the marker file to connect.
- `af_local_send_secret()`, `af_local_recv_secret()`, `af_local_send_cred()`, `af_local_recv_cred()`, `af_local_connect()`, and `af_local_accept()` implement the stream authorization and peer-credential exchange.

## Control Flow

`socket()` creates an underlying AF_INET stream or datagram socket but records the requested AF_LOCAL family in the handler. `socketpair()` binds loopback sockets to ephemeral ports, connects the pair, accepts the stream side when needed, marks both handlers connected, and initializes credentials for AF_LOCAL stream pairs.

`bind()` validates and copies the Unix path, checks that it does not exist, binds the underlying socket to loopback, discovers the ephemeral port, then creates a filesystem file with `FILE_ATTRIBUTE_SYSTEM`. The file content starts with `SOCKET_COOKIE`, the port, socket type, and generated connection secret. Filesystem metadata operations such as `fstat`, `fchmod`, `fchown`, `facl`, `link`, and `fstatvfs` delegate to disk-file handlers when the socket path is being viewed as a filesystem object or opened via `O_PATH`.

`connect()` resolves the socket file through `get_inet_addr_local()`, checks type compatibility, stores the peer path, initializes local credentials for stream sockets, and uses the inherited nonblocking Winsock connect/event path. For stream sockets, `af_local_connect()` and `af_local_accept()` temporarily force blocking mode, exchange the secret in both directions, then exchange `struct ucred`; failures shut down or close the underlying socket and surface connection errors. Receive paths translate loopback peer addresses back into AF_LOCAL `sockaddr_un`, including generated abstract names for datagram replies.

## Dependencies

The file depends on `socket_inet.cc`'s Winsock event and send/receive machinery through `fhandler_socket_wsock`, NT file APIs for creating/opening marker files, `path_conv` for Cygwin path resolution, ACL/security helpers for file permissions, `RtlGenRandom` for secrets, Cygwin fd allocation, and standard socket headers including `sys/un.h`.

## Integration Points

AF_LOCAL sockets integrate with ordinary Cygwin socket syscalls, `O_PATH` filesystem access to socket pathnames, `stat`/`chmod`/`chown`/ACL/link operations on socket files, `SO_PEERCRED`/`getpeereid`, `SO_REUSEADDR`, timeout and buffer socket options, `dup`, `fork`, and `exec` through the inherited Winsock fixup paths.

## Risks

The socket-file protocol is not atomic end to end, so the code explicitly handles sharing violations while another process is creating the marker file. Security depends on marker file permissions, the SYSTEM attribute, the cookie, and the generated secret. The stream credential handshake is blocking by design and can interact poorly with unusual connect-before-accept flows; `SO_PEERCRED` can disable it only in a narrow pre-connect state. Descriptor passing is explicitly unimplemented for AF_LOCAL `sendmsg`. The implementation exposes AF_LOCAL semantics through loopback ports, so firewall, Winsock, and local networking behavior can leak into Unix-domain behavior.

## Test/Build Signals

Build signals include Winsock header compatibility and references to NT security/path APIs. Runtime coverage should include AF_LOCAL stream and datagram bind/connect/send/recv, socketpair for both types, stale/non-socket marker files, concurrent connect during marker creation, permission failures on socket files, `O_PATH` open/stat/link/chmod/chown paths, `SO_PEERCRED` success and disabled modes, datagram `recvfrom` address translation, nonblocking connect, timeout options, and fork/dup inheritance of local sockets.
