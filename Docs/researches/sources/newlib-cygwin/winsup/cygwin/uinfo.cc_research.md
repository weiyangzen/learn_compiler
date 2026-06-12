# Research: sources/newlib-cygwin/winsup/cygwin/uinfo.cc

## Purpose
Implements Cygwin user, group, login, home-directory, NSS, SID, passwd, and group lookup logic, bridging POSIX uid/gid views to Windows tokens, SIDs, SAM, LSA, LDAP/AD, `/etc/passwd`, `/etc/group`, and cygserver.

## Important APIs/data structures
Important APIs include `cygheap_user::init`, `uinfo_init`, `getlogin_r`, `getuid`, `geteuid`, `cygheap_user::ontherange`, `cygheap_pwdgrp::init`, `nss_init_line`, `_nss_init`, `cygheap_domain_info::init`, `pwdgrp::add_account_*`, `pwdgrp::check_file`, `fetch_account_from_file`, `construct_sid_from_name`, `fetch_account_from_windows`, and `fetch_account_from_cygserver`; key structures include `cygheap_user`, `cygheap_pwdgrp`, `pwdgrp`, `fetch_user_arg_t`, `cygsid`, `cygpsid`, and Windows token/domain records.

## Control flow
Startup initializes identity from environment and process token, sets owner/DACL state, resolves passwd/group entries, parses NSS once per process tree, then lookup paths consult files/caches, Windows/LDAP, and cygserver before formatting passwd/group lines for cache insertion.

## Dependencies
Depends on many Cygwin internals (`cygheap`, `pinfo`, `registry`, `environ`, `tls_pbuf`, `miscfuncs`, `ntdll`, `ldap`, `cygserver_pwdgrp`) plus Windows token, LSA, NetAPI, LookupAccount, directory-service, registry, and profile APIs.

## Integration points
Feeds POSIX identity APIs, process credentials, file ownership translation, group membership, spawn/setuid behavior, home and Windows environment variables, and cygserver account caching.

## Risks
This is security-sensitive: stale caches, wrong domain offsets, token primary-group mistakes, LDAP fallback errors, or special account regressions can change uid/gid meaning or process access rights.

## Test/build signals
Build requires the full Cygwin/Windows identity stack; runtime signals include `getuid/getgid/getlogin`, passwd/group enumeration, setuid/spawn behavior, and LTP identity tests listed in the testsuite makefile.
