# Research: sources/uclibc-ng/include/netinet/tcp.h

## Purpose
Defines TCP socket option constants and, under miscellaneous extensions, TCP header, state, option, statistics, and MD5 signature structures.

## Important APIs/Data Structures
Always exports `TCP_NODELAY`, `TCP_MAXSEG`, `keepalive`, `repair`, `fast-open`, `MD5`, `zero-copy`, `and related socket option numbers. Under __USE_MISC`, `defines tcp_seq`, `struct tcphdr`, `TCP flags TH_*`, `TCP connection state enum`, `TCP option constants`, `SOL_TCP`, `enum tcp_ca_state`, `struct tcp_info`, `and struct tcp_md5sig`.

## Control Flow
Miscellaneous extensions gate packet-header and telemetry structs. Byte-order branches define TCP bitfields for header offset and flags in `struct tcphdr`.

## Dependencies
Includes `<features.h> always and`, `under __USE_MISC`, `<sys/types.h>`, `<sys/socket.h>`, `and <stdint.h>`.

## Integration Points
Used by socket applications setting TCP options, raw packet parsers, diagnostics consuming `TCP_INFO`, and BGP/security software using TCP MD5 signatures.

## Risks
Socket option numbers must track Linux kernel ABI. Bitfield layout depends on endian definitions. `struct tcp_info` can drift against newer kernels if not maintained.

## Test/Build Signals
Compile tests should cover option constants with and without `__USE_MISC`; runtime smoke tests can call `getsockopt(TCP_INFO)` where supported.
