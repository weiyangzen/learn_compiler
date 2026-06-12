# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/procnet.cc

## Purpose

This file implements the `/proc/net` virtual filesystem subset currently represented by `if_inet6`. It exposes IPv6 interface address information in a Linux-compatible `/proc/net/if_inet6` text format, backed by Windows IP Helper adapter data.

## Important APIs and Data Structures

- `procnet_tab[]` defines `/proc/net` entries: `.`, `..`, and `if_inet6`.
- `fhandler_procnet::exists()`, `fstat()`, `readdir()`, `open()`, and `fill_filebuf()` implement the table-driven virtual directory and file behavior.
- `format_procnet_ifinet6(void *, char *&)` builds one output row per IPv6 unicast adapter address.
- `get_scope(struct in6_addr *)` maps IPv6 address class to Linux scope values.
- `dad_to_flags[]` maps Windows duplicate-address-detection state to Linux-style flags.
- External `get_adapters_addresses(PIP_ADAPTER_ADDRESSES *, ULONG family)` supplies Windows adapter address data.

## Control Flow

Path classification skips `/proc/`, then the `net` component, and treats bare `/proc/net` as the root directory. For `if_inet6`, `exists` only reports the virtual file if IPv6 adapter data is available.

`readdir` emits entries from `procnet_tab`, but suppresses `if_inet6` when `get_adapters_addresses(NULL, AF_INET6)` reports no IPv6 data. `open` follows the common proc virtual pattern: directories become `diropen`, writes are rejected, unknown creates return read-only filesystem errors, and valid files are formatted into `filebuf`.

The formatter first fetches IPv6 adapter data, sizes the output buffer conservatively at 100 bytes per unicast address, then emits 32 hex digits of address, interface index, prefix length, scope, DAD flags, and adapter name.

## Dependencies

- Windows networking headers and IP Helper API structures: `IP_ADAPTER_ADDRESSES`, `IP_ADAPTER_UNICAST_ADDRESS`, `sockaddr_in6`, and DAD state values.
- Cygwin virtual filesystem infrastructure: `fhandler_proc`, `fhandler_virtual`, `virt_tab_search`, `virt_ftype_to_dtype`, and `filebuf` management.
- Byte-order and IPv6 classification helpers: `ntohs`, `IN6_IS_ADDR_LOOPBACK`, `IN6_IS_ADDR_LINKLOCAL`, `IN6_IS_ADDR_SITELOCAL`, and `IN6_IS_ADDR_V4COMPAT`.

## Integration Points

- `/proc` root routing in `proc.cc` delegates the `net` directory to `FH_PROCNET`.
- `get_adapters_addresses` is shared networking infrastructure outside this file; this handler only consumes its result and frees the allocated adapter list.
- Linux compatibility consumers expect `/proc/net/if_inet6` columns and flags to match conventional procfs output closely enough for scripts.

## Risks

- The file appears and disappears depending on IPv6 adapter availability, which can affect directory reads and open races.
- Buffer sizing assumes 100 bytes per address row; future longer adapter names or format changes would need re-evaluation.
- DAD state indexing assumes Windows enum values line up with `dad_to_flags`.
- The code suppresses the file when `get_adapters_addresses` fails, so transient IP Helper errors look like absence of the proc entry.

## Test and Build Signals

- Build signals include successful compilation with Winsock/IP Helper headers and `__INSIDE_CYGWIN_NET__` configuration.
- Directory tests should verify `/proc/net` opens as a directory and includes `if_inet6` when IPv6 address data exists.
- File tests should validate `/proc/net/if_inet6` row structure: 32 lowercase hex address chars, interface index, prefix length, scope, flags, and adapter name.
- Environments without IPv6 data should verify graceful absence or empty behavior without crashes.
