# Research: sources/newlib-cygwin/winsup/cygwin/sec/base.cc

## Purpose
This file provides the foundational security descriptor and access-check operations for Cygwin files, registry keys, and generic objects. It fetches and sets Windows security descriptors, derives POSIX attributes, creates descriptors from POSIX attributes, adjusts just-created file ACLs, and checks file/registry access.

## Important APIs/Data Structures
- Descriptor APIs: `get_file_sd`, `set_file_sd`, `get_object_sd`, `set_object_sd`, `create_object_sd_from_attribute`.
- Attribute APIs: `get_file_attribute`, `get_reg_attribute`, `get_object_attribute`, `set_object_attribute`, `set_created_file_access`.
- ACE helpers: `add_access_allowed_ace`, `add_access_denied_ace`, `set_security_attribute`.
- Access checks: `check_file_access`, `check_registry_access`, internal `check_access`.
- Uses `security_descriptor`, `path_conv`, NT object attributes, ACLs, `GENERIC_MAPPING`, and Cygwin uid/gid/mode translation from `acl.cc`.

## Control Flow
`get_file_sd` allocates a security descriptor, tries the existing handle, reopens with `READ_CONTROL` if needed, and for just-created files optionally inspects the parent directory to mark inherited DACLs with `SE_DACL_AUTO_INHERITED`. `set_file_sd` tries the supplied handle and then reopens with `WRITE_DAC`/`WRITE_OWNER` before setting DACL or full owner/group/DACL information.

Attribute getters call descriptor getters and `get_posix_access`, falling back to current uid/gid when ACLs are unavailable. `set_created_file_access` reads the inherited/default descriptor for a new file, converts it to POSIX ACL entries, masks permissions by requested mode and umask, synthesizes default directory entries when needed, converts back to a security descriptor, and applies it. Access checks use direct `NtOpenFile` for filesystem paths and `NtAccessCheck` for registry descriptors, with backup/restore privilege fallback.

## Dependencies
The file depends on Cygwin path/fhandler/dtable/pinfo/cygheap/NT/TLS buffer infrastructure, `<aclapi.h>`, and Windows NT security APIs. It relies heavily on `get_posix_access` and `set_posix_access` from `acl.cc`.

## Integration Points
Disk file creation, chmod/chown-like operations, stat attribute derivation, object security setup, `access(2)`, and registry access checks all route through this layer. `set_created_file_access` is a key integration point between Windows inheritance and POSIX creation semantics.

## Risks
The `NtOpenFile` option expressions mix ternary and bitwise operators and must preserve intended precedence. Inheritance detection is optimized by inspecting parent inheritable ACEs rather than converting descriptors, so it depends on the matching logic in `get_posix_access`. Access checks must account for backup/restore privileges without over-granting execute access. Any error mapping change affects POSIX errno behavior.

## Test/Build Signals
Tests should cover descriptor read/write through existing and reopened handles, just-created files with and without parent inheritable ACEs, chmod/chown security writes, symlink permissions, umask application, backup/restore privilege access, registry read/write checks, and remote/share ACL failure handling.
