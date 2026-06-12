# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/socket.cc

## Purpose

This file implements common metadata and ioctl behavior for Cygwin socket file handlers. It supplies `/proc` names, stat ownership/mode state, interface-query ioctls, nonblocking flag handling, and minimal filesystem-like operations for socket descriptors.

## Important APIs and Data Structures

- `fhandler_socket::fhandler_socket()` initializes owner, group, mode, and send/receive timeouts.
- `fhandler_socket::get_proc_fd_name(char *buf)` formats descriptors as `socket:[ino]`.
- `fhandler_socket::ioctl(unsigned int cmd, void *p)` handles interface queries such as `SIOCGIFCONF`, `SIOCGIFFLAGS`, address/netmask/MTU/index lookups, friendly names, and legacy pre-1.7.0 ifreq command numbers.
- `fhandler_socket::fcntl(int cmd, intptr_t arg)` maps `F_SETFL` nonblocking changes through `FIONBIO`.
- `fhandler_socket::fstat`, `fstatvfs`, `fchmod`, and `fchown` maintain POSIX metadata on the socket fhandler.
- `struct __old_ifreq` and old `SIOCGIF*` macros support compatibility with older Cygwin ABI shapes.

## Control Flow

Interface ioctls either copy the caller's `ifconf`, translate old commands to the current `struct ifreq` size, or enumerate interface data through external `get_ifconf`. For single-interface queries, the handler builds a temporary 64-entry interface list, optionally allocates friendly-name storage, searches by `ifr_name`, and copies the requested union data back to the caller. Unsupported socket ioctls fall back to `fhandler_base::ioctl`.

`F_SETFL` computes requested `O_NONBLOCK`, calls `ioctl(FIONBIO)` only when the bit changes, then updates the fhandler flags. `open` rejects opening a socket object as a path with `ENXIO`. `fstat` synthesizes socket device, inode, owner, group, mode, and zero size. Ownership changes are accepted for administrators, current/unchanged uid or gid, or supplementary-group membership; otherwise they fail with `EPERM`.

## Dependencies

The file depends on socket and interface declarations from `<sys/socket.h>` and Cygwin network headers, byte order declarations, VFS stat definitions, ACL declarations, `tls_pbuf.h`, and base fhandler infrastructure. It calls external `get_ifconf` from `net.cc`, identity helpers such as `getgroups`, token membership checks such as `check_token_membership(well_known_admins_sid)`, and Cygwin formatting helpers.

## Integration Points

This is a base socket fhandler layer used by concrete socket implementations. It integrates with `/proc/<pid>/fd` display, `stat` and `fstatvfs`, POSIX `fcntl`, interface-query ioctls used by networking tools, `chmod`/`chown` emulation for socket descriptors, and link behavior delegated to `fhandler_base`.

## Risks

The interface query path uses a fixed 64-entry stack allocation, so systems with more interfaces or unexpectedly large friendly-name data can miss entries. `getpeereid` is a stub returning `EINVAL`, so callers expecting peer credentials need a derived or separate implementation. The compatibility conversion for old ioctl numbers depends on structure size encoding. The `fchown` permission check allows some changes based on either uid or gid rules, so security behavior depends on matching POSIX expectations elsewhere in Cygwin.

## Test and Build Signals

Build signals include declarations for current and legacy `ifreq` shapes plus the external `get_ifconf` symbol. Runtime tests should cover `SIOCGIFCONF`, individual interface ioctls, legacy ioctl conversion, null argument `EINVAL`, nonblocking `fcntl` transitions, `fstat` inode parsing from proc names, `fchmod`, permitted and denied `fchown`, `facl` returning `EOPNOTSUPP`, and `open` returning `ENXIO`.
