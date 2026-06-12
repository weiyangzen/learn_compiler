# Research: sources/newlib-cygwin/winsup/cygwin/grp.cc

## Purpose
Implements group database lookup and supplementary group management for Cygwin. It maps Unix group APIs onto Cygwin caches, `/etc/group`, cygserver, Windows account databases, LDAP-assisted lookup, and token group SIDs.

## Important APIs/Data Structures
`pwdgrp::parse_group`, `init_grp`, and `find_group` parse/cache `struct group` records with associated SIDs. Lookup APIs include `internal_getgrsid`, `internal_getgrnam`, `internal_getgrgid`, `getgrgid_r`, `getgrnam_r`, `getgrgid`, and `getgrnam`. Enumeration uses `gr_ent` plus `setgrent`, `getgrent`, `endgrent`, and filtered variants. Group membership APIs include `internal_getgroups`, `getgroups`, `initgroups`, `getgrouplist`, and `setgroups`.

## Control Flow
Lookups initialize NSS settings, check cygserver/file/Windows caches, then fetch from configured sources. Reentrant APIs copy group name/password into caller buffers and omit member lists. Enumeration walks caches and local Windows groups. `internal_getgroups` first honors explicit `setgroups` state, otherwise queries the process or impersonation token, resolves cached SIDs, batches unresolved SIDs through `LsaLookupSids` when database lookup is enabled, and returns gids or `EINVAL` on buffer overflow.

## Dependencies
The file depends on Cygwin `cygheap->pg` NSS/cache state, SID helpers, LDAP helpers, Windows NetAPI/LSA/token APIs, process/user impersonation state, passwd lookup, and TLS temporary buffers.

## Integration Points
These functions back libc group APIs and utilities such as `mkgroup` through internal filtered enumeration. `initgroups` and `setgroups` update `cygheap->user.groups`, which later affects token/group behavior and `getgroups`.

## Risks
SID-to-gid resolution can be slow or unavailable in domain environments, so the code carefully avoids LSA calls when DB lookup is disabled. Buffer sizing and non-reentrant static storage are compatibility-sensitive. Group member lists are deliberately not generated; callers expecting `gr_mem` contents may see only a null list.

## Test/Build Signals
Tests should cover `/etc/group` parsing, Windows local/domain groups, cygserver caching, disabled DB lookups, impersonated users, `getgroups(0,NULL)`, small buffers for reentrant APIs, `setgroups` invalid gids, and `initgroups`/`getgrouplist` for domain users. Build needs Windows `lm.h`, `ntsecapi.h`, and Cygwin SID/cache types.
