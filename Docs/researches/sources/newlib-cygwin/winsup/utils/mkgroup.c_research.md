# Research: sources/newlib-cygwin/winsup/utils/mkgroup.c

## Purpose
`mkgroup.c` writes `/etc/group`-style account entries to stdout. It can enumerate local groups, domain groups, current primary group, built-in groups, and UNIX/Samba groups, while respecting Cygwin account source configuration.

## Important APIs/Data Structures
- `domlist_t` records requested domain or machine enumeration targets and whether names should be domain-qualified.
- `sidbuf` stores the current primary group SID.
- `DBGSID` and `builtin_sid_list` avoid printing BUILTIN SIDs repeatedly across enumeration sources.
- `enum_local_groups`, `enum_groups`, and `enum_unix_groups` implement local alias, domain global group, and Samba UNIX group enumeration.
- `put_sid` formats Windows SIDs as `S-1-...` strings.

## Control Flow
`main` sets binary stdout for pipes, initializes locale, fetches the current primary group SID, and if invoked without options delegates enumeration to `cygwin_internal(CW_SETENT/CW_GETENT)` for primary/local/builtin groups. With options, it builds a `domlist`, validates separators and filters, optionally emits Cygwin NSS-backed groups, prints the current group if requested and not already seen, then falls back to Win32 NetAPI enumeration for explicit remote machines and UNIX/Samba ranges.

## Dependencies
The file depends on Win32 token and SID APIs, NetAPI (`NetLocalGroupEnum`, `NetGroupEnum`, `LookupAccountNameW`, `LookupAccountSidW`), and Cygwin `cygwin_internal` NSS enumeration calls. It also uses locale conversion functions for multibyte/wide account names.

## Integration Points
The utility integrates Cygwin NSS configuration (`CW_GETNSSSEP`, `CW_GETNSS_GRP_SRC`) with Windows account databases.

## Risks
Remote/domain enumeration can be slow or fail due to permissions, domain controller availability, or malformed optional arguments. UNIX range enumeration can be expensive for large ranges. Fixed arrays cap requested domains/machines at 32 and built-in SIDs at 100. The source snapshot includes duplicated `switch` and separator initialization lines that should be reviewed if compilation fails.

## Test/Build Signals
Source-visible build signals are the Windows NetAPI/SID, Cygwin version/internal, getopt, locale, and group header includes. Runtime signals include `mkgroup`, `mkgroup -c`, `mkgroup -l`, `mkgroup -L MACHINE`, `mkgroup -d DOMAIN`, `mkgroup -g NAME`, and error paths for invalid separators or duplicate domains.
