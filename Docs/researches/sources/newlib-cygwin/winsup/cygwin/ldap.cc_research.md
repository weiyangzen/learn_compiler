# Research: sources/newlib-cygwin/winsup/cygwin/ldap.cc

## Purpose

`sources/newlib-cygwin/winsup/cygwin/ldap.cc` implements Cygwin Active Directory LDAP helpers for passwd/group discovery, RFC2307 attribute lookup, domain base discovery, and interruptible LDAP operations.

## Important APIs/Data Structures

`cygheap_pwdgrp::init_ldap_user_attr`, `cyg_ldap::connect_ssl`, `connect_non_ssl`, `connect`, `search_s`, `search`, `fetch_ad_account`, `fetch_unix_sid_from_ad`, `fetch_posix_offset_for_domain`, paged-search helpers, attribute arrays such as `std_user_attr`, `group_attr`, `rootdse_attr`, and filter macros for account/SID/UID/GID queries.

## Control Flow

Initialization builds attribute lists from NSS schemes. Connection and search operations run inside `cygthread` workers so Cygwin waits can remain signal-aware; the helper maps LDAP errors to errno values. Search methods construct LDAP filters, perform base/subtree or paged queries, extract requested attributes/SIDs, and clean up LDAP messages between calls.

## Dependencies

Direct dependencies are `winsup.h`, Windows LDAP/NetAPI/domain headers, `sys/param.h`, `ldap.h`, `cygerrno.h`, `security.h`, path/fhandler/dtable/cygheap internals, registry and pinfo helpers, and TLS print buffers.

## Integration Points

This file is linked into the Cygwin runtime/libc support layer and is reached by applications through the public function names it implements.

## Risks

LDAP calls can block or return Windows-specific error codes, so interruptible worker handling and error mapping are critical. Filter construction must avoid truncation, and AD schema differences can leave attributes missing even when the account exists.

## Test/Build Signals

Build signals are successful linkage against LDAP, NetAPI, AD domain, registry, cygheap, and security helpers. Runtime signals include domain connection/search tests, NSS passwd/group lookup through AD attributes, paged enumeration, signal interruption during slow LDAP operations, and precise errno mapping for no-result and failure cases.
