# Research: sources/newlib-cygwin/winsup/cygwin/include/sys/acl.h

## Purpose

`sources/newlib-cygwin/winsup/cygwin/include/sys/acl.h` declares Cygwin POSIX.1e-style access-control-list types, constants, and libc ACL entry points for files and file descriptors.

## Important APIs/Data Structures

`acl_t`, `acl_entry_t`, `acl_permset_t`, `acl_tag_t`, `acl_type_t`, tag constants such as `ACL_USER_OBJ`, permission bits `ACL_READ`/`ACL_WRITE`/`ACL_EXECUTE`, entry selectors `ACL_FIRST_ENTRY`/`ACL_NEXT_ENTRY`, and prototypes for `acl_get_file`, `acl_set_file`, `acl_get_fd`, `acl_set_fd`, `acl_from_text`, `acl_to_text`, `acl_valid`, and ACL memory/entry/permission helpers.

## Control Flow

There is no executable control flow in this header. Consumers include it to obtain constants, structure layouts, inline helpers, and function prototypes; runtime behavior is provided by the corresponding Cygwin runtime or delegated system headers.

## Dependencies

Direct include dependencies are `_ansi.h`, `sys/types.h`, `sys/stat.h`. The file also depends on stable Cygwin/newlib type definitions and any provider headers named by those includes.

## Integration Points

Installed under Cygwin include paths, this file is consumed by user programs, libc/newlib code, and Cygwin runtime sources that need the `acl.h` ABI.

## Risks

Changes can break source compatibility, binary structure layout, ioctl/request numbers, or macro values expected by portable Unix code. Guard macros and C++ linkage blocks must remain correct for mixed C/C++ consumers.

## Test/Build Signals

Build signals are successful preprocessing in C and C++ modes and compilation of consumers using the exported constants, structures, and prototypes from `acl.h`.
