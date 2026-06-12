# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/security.h

Purpose: Declares Cygwin's Windows security, SID, POSIX id mapping, token, ACL, and security-descriptor interfaces. It is the main internal bridge between POSIX uid/gid/mode/ACL semantics and Windows access control.

Important APIs/data structures: Mapping macros define illegal ids, POSIX offsets, UNIX id mapping, DACL/security descriptor sizes, SID helpers, privilege constants, and access-bit groups. `cygpsid` wraps a `PSID` without ownership and provides id lookup, string conversion, comparison, and debug output. `cygsid` owns SID storage and supports assignment from PSID/string, well-known marking, creation, append, passwd/group extraction, and debug printing. `cygsidlist` stores normal and well-known SID lists. `security_descriptor` owns a dynamically allocated security descriptor buffer. `user_groups` stores primary group SID, supplementary SID list, and change state.

Control flow: Identity code initializes user info, maps SIDs to uid/gid, constructs SID lists, queries privileges, builds or reads security descriptors, checks access, maps POSIX ACLs, and creates/verifies logon tokens. Privilege push/pop macros impersonate a duplicated token, adjust a privilege, then restore impersonation.

Dependencies: Includes `<accctrl.h>` and `<dsgetdc.h>`; uses Windows security types, Cygwin `path_conv`, passwd/group structs, ACL structs, LDAP-related account data, and shared security attributes.

Integration points: File and registry permission checks, chmod/chown/stat, ACL APIs, user/group lookup, logon/token creation, setuid impersonation, profile loading, LSA policy access, and shared object security all depend on this header.

Risks: SID ownership differs between `cygpsid` and `cygsid`; storing the pointer wrapper in movable memory is unsafe. POSIX id offset choices can collide only if assumptions fail, but collisions would be severe. Privilege macros create local `_dup_token` variables and must be used as balanced scopes. ACL/security descriptor buffer sizes are near Windows limits.

Test/build signals: Build should catch missing Windows security declarations. Runtime signals include SID string round trips, uid/gid mapping, chmod/stat consistency, ACL set/get, registry access checks, token verification, setuid privilege restoration, and handling of well-known/disabled/domain accounts.
