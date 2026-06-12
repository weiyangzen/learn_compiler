# Research: sources/newlib-cygwin/winsup/cygwin/sec/posixacl.cc

## Purpose
This file implements the POSIX/libacl-style ACL API on top of Cygwin's Solaris-style `aclent_t` ACL engine. It provides ACL object allocation, mutation, validation, serialization, text conversion, file/fd get/set operations, Linux libacl extensions, and FreeBSD compatibility helpers.

## Important APIs/Data Structures
- Core libacl APIs: `acl_init`, `acl_dup`, `acl_free`, `acl_valid`, `acl_create_entry`, `acl_delete_entry`, `acl_get_entry`, `acl_calc_mask`, permission/tag/qualifier getters and setters.
- Serialization/text: `acl_size`, `acl_copy_ext`, `acl_copy_int`, `acl_from_text`, `acl_to_text`, `acl_to_any_text`.
- File operations: `acl_get_fd`, `acl_get_file`, `acl_set_fd`, `acl_set_file`, `acl_delete_def_file`, nonportable fd/link variants.
- Extensions: `acl_check`, `acl_cmp`, `acl_entries`, `acl_equiv_mode`, `acl_error`, `acl_extended_*`, `acl_from_mode`, `acl_get_perm`, `acl_is_trivial_np`, `acl_strip_np`.
- Uses `acl_t`, `acl_entry_t`, `acl_permset_t`, `__acl_t`, `__acl_ext_t`, and `aclent_t` entries.

## Control Flow
In-memory ACL objects are arrays with `count`, `max_count`, `next`, `deleted`, and `magic` fields. Entry descriptors encode the owning ACL and index through helper macros/functions from `sec_posixacl.h`. Most APIs validate inside Cygwin `__try`/`__except` blocks, manipulate `aclent_t` fields, and return POSIX-style errno results.

File get operations call fhandler `acl_get`, which checks filesystem ACL support, opens the file with read-control access if needed, calls `facl(GETACL)`, then returns either access entries or default entries with the default flag stripped. File set operations merge either new access entries with existing default entries or existing access entries with new default entries, add `ACL_DEFAULT` when writing default ACLs, and call `facl(SETACL)`. Socket file handlers delegate to disk-file handling when the socket has a filesystem path.

## Dependencies
The file depends on `winsup.h`, `cygerrno.h`, path/fhandler/dtable/cygheap/TLS buffer infrastructure, `sec_posixacl.h`, and `<acl/libacl.h>`. It reuses `__aclcheck`, `__aclcalcmask`, `__aclsort`, `__acltotext`, and `__aclfromtext` from `acl.cc`.

## Integration Points
This is the public libacl compatibility surface for Cygwin applications. It bridges to the Solaris ACL implementation via `facl`, to path resolution via `build_fh_name`, and to file descriptor handling via `cygheap_fdget`. It also provides Linux and FreeBSD extension compatibility expected by portable software.

## Risks
Deleted entries remain in arrays until serialization/duplication, so APIs must consistently skip `ACL_DELETED_TAG`. `acl_delete_def_file` uses a stack-allocated ACL header with no entry allocation, relying on zero count. File set/get merging can accidentally drop default ACLs or access ACLs if counts and flags are mishandled. Many functions trust encoded entry handles inside exception blocks; ABI changes in `sec_posixacl.h` would affect nearly every API.

## Test/Build Signals
Tests should cover allocation, duplication excluding deleted entries, entry iteration, mask calculation and creation, qualifier handling, text round trips, external/internal serialization, access/default file ACL get/set, socket filesystem delegation, extended/trivial detection, mode equivalence, `acl_strip_np`, invalid handle protection, and max-entry/ENOSPC cases.
