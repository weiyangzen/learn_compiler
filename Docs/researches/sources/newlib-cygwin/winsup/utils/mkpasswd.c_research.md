# Research: sources/newlib-cygwin/winsup/utils/mkpasswd.c

## Purpose
`mkpasswd.c` writes `/etc/passwd`-style account entries to stdout. It enumerates local, domain, current, built-in, and UNIX/Samba users and formats names, UIDs/GIDs, SIDs, home directories, and shells using Cygwin-compatible conventions.

## Important APIs/Data Structures
- `domlist_t` mirrors `mkgroup.c` for local/domain targets and domain-qualified names.
- `sidbuf curr_user` and `curr_pgrp` store token user and primary group SIDs.
- `enum_users` emits local/domain users through NetAPI `USER_INFO_3`.
- `enum_unix_users` emits Samba UNIX users from names or UID ranges.
- `passed_home_path` optionally overrides generated home directories.

## Control Flow
`main` initializes output mode and locale, fetches current user/group SIDs, and if no options are supplied delegates to `cygwin_internal(CW_SETENT/CW_GETENT)` for default NSS passwd enumeration. With options, it builds target domain/machine requests, validates path and separator options, emits matching Cygwin NSS entries when possible, prints the current user if needed, then enumerates explicit remote machines using `enum_users` and optional UNIX/Samba enumeration.

## Dependencies
The file depends on Cygwin passwd/NSS internals (`CW_GETNSSSEP`, `CW_GETNSS_PWD_SRC`, `CW_SETENT`, `CW_GETENT`, `CW_GETPWSID`), Windows token/SID functions, NetAPI user enumeration, `LookupAccountNameW`/`LookupAccountSidW`, and `cygwin_conv_path` for Windows home directory conversion.

## Integration Points
`mkpasswd` bridges Windows account databases into Cygwin passwd-format output and follows the same NSS source conventions as Cygwin runtime account lookup.

## Risks
Domain and remote machine enumeration depends on network/account permissions and can be slow. Manual buffer handling around usernames, home paths, and wide/multibyte conversion needs care. The `--path-to-home` option copies into a fixed `PATH_MAX` buffer. The source snapshot contains duplicated lines in `enum_users` and comments, which should be checked before modifying build logic.

## Test/Build Signals
Source-visible build signals are the Windows NetAPI/SID, Cygwin version/internal, getopt, locale, passwd, and path conversion includes. Runtime smoke tests include `mkpasswd`, `mkpasswd -c`, `mkpasswd -l`, `mkpasswd -L MACHINE`, `mkpasswd -d DOMAIN`, `mkpasswd -u USER`, and `mkpasswd -p /custom/home`.
