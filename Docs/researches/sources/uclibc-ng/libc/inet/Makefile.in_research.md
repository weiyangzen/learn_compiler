# Research: sources/uclibc-ng/libc/inet/Makefile.in

## Purpose
Selects libc inet/networking source files according to uClibc feature toggles and maps them to object files included in libc.

## Important APIs/Data Structures
Important make variables include `INET_DIR`, `INET_OUT`, `V4_OR_V6`, `CFLAGS-y-libc/inet`, `CSRC-y`, `feature-qualified CSRC-*`, `socketcalls_CSRC-*`, `INET_SRC`, `INET_OBJ`, `and libc-y`.

## Control Flow
Make computes whether IPv4 or IPv6 support is enabled, defines `RESOLVER` as `resolv.c`, appends address, resolver, database, socket, and ether sources behind feature guards, converts selected C files into object paths, and appends them to `libc-y`.

## Dependencies
Depends on feature toggles including `UCLIBC_HAS_IPV4`, `UCLIBC_HAS_IPV6`, `UCLIBC_HAS_RESOLVER_SUPPORT`, `UCLIBC_HAS_SOCKET`, `UCLIBC_LINUX_SPECIFIC`, `and UCLIBC_HAS_CRYPT_IMPL`. It also depends on multi-source wrapper files that include shared implementation units.

## Integration Points
Included by `libc/Makefile.in`, making inet objects part of libc. The `RESOLVER` define is required by the many resolver wrapper translation units in this work item.

## Risks
Feature guards are easy to misread: resolver wrappers can be built under IPv4/IPv6 support while additional resolver APIs require `UCLIBC_HAS_RESOLVER_SUPPORT`. Unused listed wrappers such as packet/formquery selectors are intentionally commented out here.

## Test/Build Signals
Build configurations should cover IPv4-only, IPv6-enabled, resolver-disabled, resolver-enabled, socket-disabled, socket-enabled, and Linux-specific `accept4` selection. Object list inspection should match expected `CSRC-y`.
