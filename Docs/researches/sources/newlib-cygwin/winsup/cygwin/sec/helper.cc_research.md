# Research: sources/newlib-cygwin/winsup/cygwin/sec/helper.cc

## Purpose
This file contains shared NT security helpers for Cygwin: global security attribute presets, well-known SID definitions, SID parsing/formatting/mapping, SID list management, `security_descriptor` memory management, privilege enablement, common ACL/security descriptor constructors, and AuthZ-based effective permission calculation.

## Important APIs/Data Structures
- Global `SECURITY_ATTRIBUTES`: `sec_none`, `sec_none_nih`, `sec_all`, `sec_all_nih`.
- Well-known SIDs: null, world, creator owner/group, authenticated users, system, admins, users, trusted installer, integrity levels, Samba UNIX fake SID.
- SID helpers: `cygpsid::get_id`, `cygpsid::string`, `cygsid::getfromstr`, `cygsid::create`, `cygsidlist` allocation/add/free methods.
- Descriptor helpers: `security_descriptor::malloc`, `realloc`, `free`.
- Privilege helpers: `privilege_luid`, `set_privilege`, `set_cygwin_privileges`.
- ACL/SD builders: `sec_acl`, `__sec_user`, `_recycler_sd`, `_everyone_sd`.
- AuthZ cache classes: `authz_ctx_cache_entry`, `authz_ctx_cache`, `authz_ctx`, exposed through `authz_get_user_attribute`.

## Control Flow
SID conversion maps Windows SIDs to POSIX IDs by checking primary process groups, Samba UNIX SID authorities, NSS passwd/group databases, LDAP remapping, and fallback ID mapping. Security descriptor wrappers own either malloc-backed or LocalFree-backed descriptors. Privilege setup enables backup, restore, and debug privileges early for administrator-like behavior.

`sec_acl` and related functions build simple DACLs granting selected SIDs, admins, and SYSTEM access. The AuthZ layer lazily initializes a resource manager, caches contexts for user SIDs, prefers token-based context creation for the current user, runs `AuthzAccessCheck`, and converts granted file bits back into POSIX read/write/execute mode bits.

## Dependencies
The file depends on Windows `authz.h`, NT security APIs, Cygwin LDAP, heap, passwd/group lookup, user/domain state, and security declarations from `security.h`. It uses SRW locks and BSD-style singly linked lists for AuthZ context cache protection.

## Integration Points
The well-known SIDs and helper constructors are used throughout Cygwin security, file handling, IPC, recycle-bin handling, and ACL conversion. `authz_get_user_attribute` is called by `acl.cc` when old/non-Cygwin ACLs need effective permission calculation for users.

## Risks
SID mapping affects identity and permissions globally. Samba/RFC2307 remapping caches can produce persistent wrong IDs if lookup behavior changes. AuthZ contexts are cached and protected by locks, so lifetime and concurrency errors can leak handles or return stale contexts. Early privilege enabling is intentionally powerful and must not expand beyond expected process tokens.

## Test/Build Signals
Signals include successful compilation with AuthZ and LDAP dependencies, SID string round trips, Samba SID to uid/gid mapping, security descriptor allocation/free paths, privilege enable/disable return values, simple DACL builder correctness, and AuthZ permission results matching Windows effective access for representative descriptors.
