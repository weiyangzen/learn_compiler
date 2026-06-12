# Research: sources/newlib-cygwin/winsup/cygwin/include/acl/libacl.h

## Purpose
Declares Cygwin's non-POSIX libacl extension API and option/error constants.

## Important APIs/Data Structures
The header defines ACL error codes `ACL_MULTI_ERROR`, `ACL_DUPLICATE_ERROR`, `ACL_ENTRY_ERROR`, and `ACL_MISS_ERROR`, plus `acl_to_any_text` option flags. It declares `acl_check`, `acl_cmp`, `acl_entries`, `acl_equiv_mode`, `acl_error`, `acl_extended_fd`, `acl_extended_file`, `acl_extended_file_nofollow`, `acl_from_mode`, `acl_get_perm`, and `acl_to_any_text`.

## Control Flow
There is no runtime control flow. It exposes declarations under `extern "C"` when compiled as C++.

## Dependencies
It includes `<sys/acl.h>` for `acl_t`, `acl_permset_t`, and related ACL types, and relies on `mode_t` being available through that include chain.

## Integration Points
Applications using Linux/libacl-compatible extensions include this header in addition to POSIX ACL headers. Implementations elsewhere in Cygwin must provide the declared functions.

## Risks
The comment says error values are synchronized with `cygwin/acl.h`; divergence would break callers interpreting `acl_check` diagnostics. The TODO block is disabled, so consumers cannot rely on permission-copy helpers here.

## Test/Build Signals
Compile tests should include this header from C and C++ and call each prototype against the Cygwin import library. Runtime tests should compare ACLs, convert ACLs to text, and verify extended ACL detection for files, fds, and symlinks.
