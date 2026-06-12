# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/pwdgrp.h

Purpose: Declares shared passwd/group cache, lookup, parsing, enumeration, and account-fetch interfaces. It connects POSIX user/group APIs to `/etc/passwd`, `/etc/group`, Windows accounts, LDAP, and cygserver-backed caches.

Important APIs/data structures: External `internal_getpw*` and `internal_getgr*` functions search by SID, name, uid, or gid. Filtered `set/get/end*pwent` and `set/get/end*grent` functions support mkpasswd/mkgroup through `cygwin_internal`. `pg_pwd` and `pg_grp` store POSIX entries plus inline SID bytes. `pwdgrp` manages a parsed cache, file attributes, line parsing, and account additions from file, Windows, or cygserver. `pg_ent` is a base enumerator with states for cache, file, builtin, local, SAM, AD, and finished. `pw_ent` and group-related derived classes expose passwd/group iteration.

Control flow: Lookup first searches or adds accounts by SID/name/id through file, Windows, LDAP, or cygserver paths. Enumeration calls `setent`, repeatedly `getent`, and `endent`, walking configured NSS sources based on `ENUM_*` flags and trusted-domain filters.

Dependencies: Includes `sync.h`, `ldap.h`, `miscfuncs.h`, and `userinfo.h`; uses `cygpsid`, `cygsid`, `cyg_ldap`, `UNICODE_STRING`, `OBJECT_ATTRIBUTES`, `NT_readline`, and `muto`.

Integration points: POSIX passwd/group APIs, identity mapping, security token creation, mkpasswd/mkgroup, and Cygwin NSS database behavior use this header. `security.h` notes that some `cygsid` population methods are implemented via this area.

Risks: The header warns not to store `cygsid` objects inside caches because reallocating cache storage would invalidate pointer-based SIDs. Enumeration source ordering and domain filtering are easy to regress. Static `pglock` must serialize cache mutation.

Test/build signals: Build validates LDAP, SID, and sync dependencies. Runtime signals include lookups by uid/gid/name/SID, cache growth without SID corruption, filtered enumeration, file-modification invalidation, cygserver fallback, and Windows/AD account discovery.
