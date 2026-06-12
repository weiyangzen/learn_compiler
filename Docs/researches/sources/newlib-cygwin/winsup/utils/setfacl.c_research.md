# Research: sources/newlib-cygwin/winsup/utils/setfacl.c

## Purpose

`setfacl.c` implements the Cygwin `setfacl` utility for modifying POSIX-style ACLs on files and directories. It can replace full ACLs, read ACL entries from a file, add or modify entries, delete specified entries, and remove extended or default ACLs.

## Important APIs and Data Structures

- `action_t` defines operation modes: delete extended/default/all, set, modify, delete, combined modify/delete, and set-from-file parsing.
- ACL entries use Cygwin `aclent_t` arrays with `MAX_ACL_ENTRIES`.
- `getperm()`, `getaclentry()`, and `getaclentries()` parse textual ACL entries into `aclent_t`.
- `searchace()`, `delace()`, `delacl()`, `modacl()`, `delallacl()`, `recompute_mask()`, and `addmissing()` transform ACL arrays.
- `setfacl()` applies the selected transformation with `acl(path, GETACL/SETACL, ...)`.

## Control Flow

`main()` parses options, builds a single requested action and ACL-entry array, validates full replacement ACLs with `aclcheck()`, then applies `setfacl()` to each path argument. `setfacl()` reads current ACLs when needed, modifies or replaces entries, recomputes masks unless disabled, adds mandatory entries for default ACL completeness, and writes the resulting ACL.

## Dependencies

The file depends on Cygwin ACL APIs, passwd/group lookup for names, POSIX permission constants, getopt, and Cygwin version metadata.

## Integration Points

It is the write-side counterpart to ACL inspection utilities and maps POSIX ACL syntax onto Cygwin's Windows-backed ACL implementation. It also supports stdin input for scripted ACL replacement.

## Risks

Incorrect ACL input can remove access or create invalid ACL state. Mask recomputation behavior is subtle, especially with explicit masks, `--mask`, and `--no-mask`. The parser mutates input strings with NUL terminators. There are duplicated `perror()` calls in one failure path, and the displayed source chunk shows an extra brace near file parsing that is worth checking against compiler behavior.

## Test and Build Signals

Build signals include Cygwin `cygwin/acl.h` and successful `aclcheck` linkage. Runtime signals include correct validation failures for duplicate or missing entries, idempotent modification of named users/groups, correct default ACL completion on directories, and expected nonzero status when any file update fails.
