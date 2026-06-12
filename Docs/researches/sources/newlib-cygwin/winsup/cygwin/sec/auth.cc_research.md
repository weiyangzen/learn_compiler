# Research: sources/newlib-cygwin/winsup/cygwin/sec/auth.cc

## Purpose
This file implements Cygwin's Windows authentication helpers: impersonation token state, password logon, linked elevated token retrieval, user profile loading, LSA policy access, domain controller discovery, server group lookup, token verification, private LSA password authentication, and S4U token creation.

## Important APIs/Data Structures
- Public/exported APIs: `issetugid`, `cygwin_set_impersonation_token`, `cygwin_logon_user`.
- Token helpers: `get_full_privileged_inheritable_token`, `set_imp_token`, `verify_token`.
- Identity/profile helpers: `extract_nt_dom_user`, `get_user_profile_directory`, `load_user_profile`.
- LSA/domain helpers: `lsa_open_policy`, `lsa_close_policy`, `get_logon_server`, `get_server_groups`, `lsaprivkeyauth`, `s4uauth`.
- Uses `cygsid`, `cygsidlist`, `user_groups`, `cyg_ldap`, Windows `TOKEN_*`, `PROFILEINFOW`, LSA, Kerberos, and MSV1_0 structures.

## Control Flow
Password logon validates inputs, extracts Windows domain/user from a passwd entry, deimpersonates before `LogonUserW`, converts passwords securely, attempts to replace restricted admin tokens with linked elevated primary tokens under TCB privilege, zeroes password memory, and restores impersonation.

Profile loading resolves or creates a profile directory, optionally discovers roaming profile paths from local SAM or LDAP, and calls `LoadUserProfileW`. Group lookup can use S4U authentication and token group enumeration. Token verification confirms TokenUser, internal Cygwin token source, primary/supplementary group expectations, and primary group membership. `lsaprivkeyauth` retrieves Cygwin or Interix private LSA password data and logs on. `s4uauth` registers/connects to LSA, chooses Kerberos for domain users or MSV1_0 for local users, builds the appropriate S4U logon payload, calls `LsaLogonUser`, and converts impersonation tokens to primary tokens for logon use.

## Dependencies
The file depends on Windows authentication APIs (`LogonUserW`, `NtQueryInformationToken`, `Lsa*`, `NetUserGetInfo`, `DsGetDcNameW`, `LoadUserProfileW`, Kerberos/MSV1_0 packages), Cygwin heap/domain/user structures, registry/NT helpers, LDAP, `cygserver_setpwd`, and `cygwin/version.h`.

## Integration Points
Authentication state feeds process creation, setuid/impersonation behavior, group membership, profile initialization, and Cygwin server password handling. `verify_token` protects reuse of tokens against requested POSIX identities. `s4uauth` is used both for logon-style tokens and identification tokens for group enumeration.

## Risks
This is security-critical. Privilege enabling (`SE_TCB_PRIVILEGE`), linked token handling, password zeroing, LSA private data, and S4U package selection must be correct. Domain/local naming edge cases can select the wrong account. Token verification intentionally tolerates extra Windows groups but must not accept missing requested groups. The file contains complex Windows-version and domain-controller assumptions.

## Test/Build Signals
Signals include successful builds with `wininet`, `ntsecapi`, `lm`, `iptypes`, `userenv`, and `secext` APIs; logon tests for local/domain users; UAC linked-token behavior; profile load/create paths; LSA private-key auth; S4U identification and primary-token conversion; and negative tests for disabled accounts, missing primary groups, invalid passwords, and restricted tokens.
