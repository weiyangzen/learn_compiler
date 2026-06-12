# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/ldap.h

## Purpose

`ldap.h` declares Cygwin's internal C++ wrapper around Windows LDAP APIs. The wrapper centralizes LDAP connection, paged search, attribute access, and account/SID lookup logic used for Active Directory and RFC2307-style Unix identity integration.

The header includes Windows LDAP headers with `DECLSPEC_IMPORT` temporarily disabled, which keeps the imported declarations suitable for Cygwin's build environment.

## Important APIs/Data Structures

The main type is `class cyg_ldap`. Its private state tracks the active LDAP session and search iteration:

- `PLDAP lh`, the LDAP connection handle.
- `PWCHAR def_context`, the default naming context.
- `PLDAPMessage msg` and `entry`, the current search result and entry.
- `PWCHAR *val` and `attr`, current attribute value/name storage.
- `bool isAD`, whether the connection is Active Directory.
- `PLDAPSearch srch_id`, the active paged/asynchronous search.
- `cygsid last_fetched_sid`, used to remember SID lookup state.

Public methods include connection primitives (`open`, `close`, `connect_ssl`, `connect_non_ssl`), synchronous search wrappers (`search_s`, `next_page_s`), attribute getters (`get_string_attribute`, `get_num_attribute`), Active Directory account lookup/enumeration (`fetch_ad_account`, `enumerate_ad_accounts`, `next_account`), POSIX ID remapping (`fetch_posix_offset_for_domain`, `remap_uid`, `remap_gid`), and convenience accessors for account properties.

## Control Flow

The wrapper lifecycle is explicit:

1. A caller constructs `cyg_ldap`, which initializes all handles and pointers to null or safe defaults.
2. `open()` connects to a domain, using SSL or non-SSL helpers and populating connection context.
3. Search methods issue LDAP queries and populate `msg`, `entry`, and attribute buffers.
4. Attribute getters pull strings or numeric values from the current entry.
5. Enumeration uses `enumerate_ad_accounts()` followed by repeated `next_account()` calls.
6. `close()` releases LDAP resources; the destructor calls `close()` automatically.

Private helpers map LDAP errors to `errno`, wait for worker-thread completion, fetch Unix SIDs from AD, and fetch RFC2307 names.

## Dependencies

This header depends on Windows LDAP headers `<winldap.h>` and `<ntldap.h>`, plus Cygwin-local types not declared here: `cygthread`, `cygsid`, `uid_t`, `gid_t`, and `NO_SID`.

It also depends on Windows pointer and handle types such as `PLDAP`, `PWCHAR`, `PCWSTR`, `PLDAPMessage`, `PLDAPSearch`, `PSID`, and `ULONG`.

The `DECLSPEC_IMPORT` push/undef/restore sequence depends on compiler support for `#pragma push_macro` and `#pragma pop_macro`.

## Integration Points

`cyg_ldap` integrates Cygwin identity management with Active Directory and RFC2307 Unix identity attributes. Its methods expose common account fields such as `sAMAccountName`, `uidNumber`, `gidNumber`, `primaryGroupID`, and `profilePath`.

It also integrates with SID handling through `cygsid`, and with process/thread infrastructure through `cygthread` waits around LDAP operations.

## Risks

Resource lifetime is sensitive. LDAP message handles, attribute values, and search IDs are stored as raw Windows LDAP pointers, so `close()` must free every owned resource and reset state consistently.

Network and directory behavior can vary by domain. AD-specific paths must handle non-AD LDAP servers, SSL failures, paging failures, missing RFC2307 attributes, and partial results.

Identity remapping is security-sensitive. Wrong UID/GID remapping or SID lookup can assign incorrect ownership or group membership.

The header exposes inline private declarations but not definitions for several helpers, so include order and implementation consistency matter.

## Test/Build Signals

Build validation should compile with the intended Windows LDAP headers while preserving `DECLSPEC_IMPORT` outside this header.

Functional tests need both success and failure paths: SSL and non-SSL connection attempts, empty/missing attributes, AD account lookup by SID, group versus user lookup, paged enumeration, and UID/GID remapping. Failure tests should verify that LDAP errors map to useful `errno` values and that `close()` leaves `is_open()` false.
