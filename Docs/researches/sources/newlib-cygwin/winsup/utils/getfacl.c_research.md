# Research: sources/newlib-cygwin/winsup/utils/getfacl.c

## Purpose

`getfacl.c` implements Cygwin's `getfacl` utility for printing POSIX ACLs, file owner/group metadata, and selected mode flags for files and directories.

## Important APIs and Data Structures

The utility uses `acl_get_file` to read access and default ACLs, and `acl_to_any_text` from `acl/libacl.h` to format them. `username` and `groupname` resolve numeric IDs through `getpwuid` and `getgrgid`, falling back to `<unknown>` strings.

Option state is local to `main`: access-only, default-only, omit-header, effective-rights mode, and numeric-ID output. Formatting flags are combined into the `options` bitmask passed to `acl_to_any_text`, including `TEXT_NUMERIC_IDS`, `TEXT_ALL_EFFECTIVE`, `TEXT_SOME_EFFECTIVE`, and `TEXT_SMART_INDENT`.

## Control Flow

`main` parses options, requires at least one file, computes ACL text-format options, and iterates over paths. For each path, it calls `stat`, fetches the access ACL unless default-only mode is requested, and fetches the default ACL for directories unless access-only mode is requested.

Unless headers are omitted, it prints file, owner, group, and setuid/setgid/sticky flag comments. It then prints the access ACL and optional default ACL, freeing ACL objects and generated text after use. Per-file errors are reported and set the final exit status to `2`.

## Dependencies

The file depends on Cygwin ACL support through `<sys/acl.h>` and `<acl/libacl.h>`, POSIX account/group lookup, `stat`, `getopt_long`, and Cygwin version macros.

## Integration Points

The output format is intended to match POSIX ACL tooling conventions, including `default:` prefixes for directory default ACLs and optional effective-right annotations. The tool integrates with Cygwin's translation of Windows security descriptors to POSIX ACLs.

## Risks

Name lookup uses static 256-byte buffers and truncates long account or group names. Default ACL retrieval is directory-only; behavior depends on Cygwin's ACL implementation for filesystems with limited ACL support. Error cleanup paths free only ACLs already obtained in each branch, so any future added allocation must preserve the per-file cleanup discipline.

## Test and Build Signals

Build validation requires Cygwin ACL headers and libacl functions. Behavioral tests should cover regular files, directories with and without default ACLs, numeric output, omitted headers, access-only and default-only modes, effective-right formatting variants, tty and non-tty indentation, and missing-file error status.
