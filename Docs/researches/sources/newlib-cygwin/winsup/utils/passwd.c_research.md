# Research: sources/newlib-cygwin/winsup/utils/passwd.c

## Purpose
`passwd.c` implements Cygwin's password and account attribute utility. It can change a user's password, lock/unlock accounts, toggle password policy flags, display status, set system password policy values, and store an obfuscated service password through Cygwin privileged-key support.

## Important APIs/Data Structures
- Option flags (`lopt`, `uopt`, `copt`, `Copt`, `eopt`, `Eopt`, `popt`, `Popt`, `Sopt`, `Ropt`) separate user, system, status, and registry-store operations.
- `GetPW` resolves a Cygwin username to Windows domain/user/server and fetches `USER_INFO_3`.
- `ChangePW` wraps `NetUserSetInfo` and `NetUserChangePassword`.
- `PrintPW` emits user password/account status and global modal settings.
- `SetModals` updates `USER_MODALS_INFO_0`.
- `caller_is_admin` checks token membership in Administrators.

## Control Flow
`main` parses options and rejects incompatible combinations. `-R` prompts for and stores/deletes a privileged password through `cygwin_internal(CW_SET_PRIV_KEY)`. System policy options call `SetModals` without a user argument. User operations resolve the target user with `GetPW`, then either update flags/status or perform password change. Non-admin callers changing their own password must verify the old password first; password entry is retried up to three times.

## Dependencies
The file depends on Windows NetAPI (`NetUserGetInfo`, `NetUserSetInfo`, `NetUserChangePassword`, `NetUserModalsGet/Set`), domain controller discovery (`DsGetDcNameW`), Win32 token/SID APIs, Cygwin passwd lookup, `cygwin_internal` domain/user extraction and privileged-key storage, and locale/wide conversion functions.

## Integration Points
The utility bridges Cygwin usernames to Windows account management. It uses Cygwin account metadata to extract Windows domain/user names and respects `LOGONSERVER` for current-user password changes.

## Risks
This is high-impact account-management code: wrong server/domain resolution can affect the wrong account or fail with confusing Windows errors. Password storage via `-R` is explicitly security-sensitive. Manual stack buffers hold passwords and converted server names. The source snapshot includes duplicated lines in `SetModals` and the `-R` prompt allocation, which should be reviewed before build work.

## Test/Build Signals
Runtime smoke tests that avoid destructive changes include `passwd -V`, `passwd -S USER`, invalid option combinations, and status on the current user. Destructive tests for lock/unlock, policy changes, and password changes require isolated Windows test accounts and administrative privilege.
