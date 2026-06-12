# Research: sources/newlib-cygwin/winsup/cygwin/sec/acl.cc

## Purpose
This file implements Solaris-compatible ACL functions and the core translation between Cygwin POSIX ACL entries (`aclent_t`) and Windows security descriptors/DACLs. It handles owner/group SID mapping, new-style Cygwin ACL encoding, old/non-Cygwin ACL interpretation, text conversion, validation, sorting, and `acl`/`facl` entry points.

## Important APIs/Data Structures
- Conversion functions: `set_posix_access`, `get_posix_access`, `setacl`, `getacl`.
- Public APIs: `acl`, `facl`, `aclcheck`, `aclsort`, `acltomode`, `aclfrommode`, `acltotext`, `aclfromtext`.
- Internal helpers: `searchace`, `getace`, `__aclcheck`, `__aclcalcmask`, `__aclsort`, `__acltotext`, `__aclfromtext`.
- Key structures and constants: `aclent_t`, `security_descriptor`, `cygpsid`, `cyg_ldap`, `CLASS_OBJ`/`DEF_CLASS_OBJ`, `CYG_ACE_*` mask bits, and temporary deny/full-ACE bits.

## Control Flow
`set_posix_access` starts from file attributes, owner/group IDs, and a verified sorted ACL. It resolves user/group IDs to Windows SIDs, optionally using Samba UNIX SID mappings, synthesizes minimal ACL entries from mode bits if no ACL is supplied, computes deny/allow ACEs according to the POSIX permission model, adds special NULL-SID ACEs for Cygwin mask and setuid/setgid/sticky metadata, and returns a self-relative security descriptor.

`get_posix_access` does the reverse. It reads owner, group, and DACL from a security descriptor, initializes base user/group/other entries, scans each ACE, detects new-style NULL-SID Cygwin markers, maps SIDs to users/groups, handles inherited/default ACEs, fixes old-style/non-Cygwin ACLs using AuthZ or token membership, synthesizes missing mask/default entries, applies just-created umask behavior, computes mode bits, and optionally copies a sorted POSIX ACL to the caller.

Text and validation functions sort and check ACL entry sets, compute masks, convert to/from Solaris or POSIX text forms, and expose mode-bit conversion helpers.

## Dependencies
The file depends on Cygwin security, path, fhandler, dtable, heap, NT, TLS buffer, and POSIX ACL headers. It calls Windows NT security descriptor APIs (`RtlCreateSecurityDescriptor`, `RtlSetOwnerSecurityDescriptor`, `RtlGetDaclSecurityDescriptor`, `RtlGetAce`, etc.) through Cygwin wrappers and relies on helper functions from `sec/base.cc` and `sec/helper.cc`.

## Integration Points
`acl` and `facl` delegate to fhandler methods. `setacl` and `getacl` are the bridge used by disk file handlers. `sec/posixacl.cc` reuses `__aclcheck`, `__aclcalcmask`, `__aclsort`, `__acltotext`, and `__aclfromtext` to implement the libacl-style API. `get_posix_access` is also used by attribute/stat code to derive POSIX mode, uid, and gid from Windows descriptors.

## Risks
This is high-risk security translation code. ACE ordering, deny-mask construction, Samba SID mapping, owner-equals-group behavior, `S_ISGID` inheritance, character-device/admin handling, and old-style ACL merge behavior are all subtle. Text conversion uses fixed temporary buffers and custom parsing. Any change can alter effective permissions or mode bits, especially for inherited ACLs, Samba shares, ptys, Microsoft accounts, and default ACLs.

## Test/Build Signals
Signals should include Cygwin build/link success, ACL round trips for simple mode-only ACLs, extended user/group ACLs, default ACLs on directories, Samba UNIX SID mappings, owner==group cases, pty/character-device ACLs, just-created files with umask, and text parse/format compatibility with Solaris and POSIX forms. Security regression tests should verify effective Windows access, not just textual ACL equality.
