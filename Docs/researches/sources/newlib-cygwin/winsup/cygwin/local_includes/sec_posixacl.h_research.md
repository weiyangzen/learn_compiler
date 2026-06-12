# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/sec_posixacl.h

Purpose: Defines Cygwin's internal POSIX ACL representation and conversion helpers. It bridges opaque `acl_t`/`acl_entry_t` handles to arrays of `aclent_t` entries.

Important APIs/data structures: `ACL_MAGIC` validates internal ACL objects. `ACL_DELETED_TAG` marks deleted entries. `TEXT_END_SEPARATOR` and `TEXT_IS_POSIX` tune text rendering. `__acl_t` stores magic, max count, active count, deleted count, iteration index, and `aclent_t *entry`. `__to_entry` encodes an ACL pointer plus 16-bit index into an opaque entry handle; `__from_entry` validates magic, bounds, and deleted entries. `__acl_ext_t` is an external counted variable-length entry array.

Control flow: ACL APIs encode entry references with `__to_entry` and decode/validate them with `__from_entry`. Shared helpers calculate masks, sort, validate, convert to text, and parse from text.

Dependencies: Includes `<cygwin/acl.h>`, `<sys/acl.h>`, and `<acl/libacl.h>`. It relies on `aclent_t` and POSIX ACL typedefs.

Integration points: Security code uses these helpers to implement POSIX ACL APIs, map ACLs to Windows security descriptors, and render/parse ACL text.

Risks: The entry encoding uses high bits of a 64-bit value, so it assumes pointer values fit the remaining bits. Stale entry handles must be rejected by magic/count/deleted checks. Variable-length external ACL allocation must match `count`.

Test/build signals: Build should validate ACL type definitions. Runtime tests should cover create/delete/get-entry iteration, deleted entry rejection, mask calculation, sort/check behavior, text round trips, and invalid magic handling.
