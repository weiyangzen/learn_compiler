# Research: sources/newlib-cygwin/winsup/cygwin/libc/minires.h

## Purpose

`minires.h` is the private header binding Cygwin's minimal resolver implementation to libc networking wrappers, resolver constants, and OS-specific DNS hooks.

## Important APIs/Data Structures

It declares Cygwin-prefixed socket and address helpers, defines `DIM`, DNS header bit masks `RD`, `RA`, `QR`, `TC`, and `ERR_MASK`, declares `os_query_t`, and aliases unused `res_state` fields as `sockfd`, `mypid`, `os_query`, and `use_os`. It also declares `minires_dprintf`, `minires_get_search`, and `get_dns_info`.

## Control Flow

The header has no runtime control flow, but it shapes the control flow in `minires.c` and `minires-os-if.c`: `DPRINTF` gates resolver debug output, `os_query_t` is the native query callback contract, and the state-field aliases let resolver code store process-local socket and hook metadata without a new structure.

## Dependencies

Dependencies include `winsup.h`, C library headers, Cygwin networking mode via `__INSIDE_CYGWIN_NET__`, `<netdb.h>`, `<arpa/nameser.h>`, and `<resolv.h>`.

## Integration Points

This is the shared contract between the resolver core and Windows-specific resolver layer. It also exposes the Cygwin socket wrapper names used by resolver transport code.

## Risks

Risks are mostly ABI and maintenance risks: reusing `struct __res_state` fields by macro alias is compact but fragile if upstream resolver layout changes. Macro names such as `sockfd` and `os_query` can also obscure actual field ownership.

## Test/Build Signals

Build signals are that both resolver source files compile with the same aliases and declarations. Review should check for drift against resolver headers and for conflicts with system macros or Windows definitions.
