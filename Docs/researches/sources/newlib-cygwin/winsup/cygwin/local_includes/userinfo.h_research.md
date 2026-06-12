# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/userinfo.h

Purpose: Defines small account-fetch argument types shared by Cygwin user/group lookup internals. It abstracts whether an account lookup is keyed by SID, name, numeric id, or a fully resolved account tuple.

Important APIs/data structures: `fetch_user_arg_type_t` enumerates `SID_arg`, `NAME_arg`, `ID_arg`, and `FULL_acc_arg`. Under `__INSIDE_CYGWIN__`, `fetch_acc_t` holds a `cygpsid`, account name, domain, and Windows `SID_NAME_USE`; `fetch_user_arg_t` stores the selected argument type plus a union of SID pointer, name, id, or full-account pointer, and a `len` field used while fetching from files or lines.

Control flow: No algorithms are implemented. Lookup code fills `fetch_user_arg_t` and dispatches to file, Windows, LDAP, or cygserver fetch routines based on `type`.

Dependencies: Depends on `cygpsid`, `PUNICODE_STRING`, and `SID_NAME_USE` when compiled inside Cygwin.

Integration points: `pwdgrp.h` uses `fetch_user_arg_t` in `fetch_account_from_line`, `fetch_account_from_file`, `fetch_account_from_windows`, and `fetch_account_from_cygserver`.

Risks: The active union member must match `type`. The `len` field is only meaningful for file/line parsing, so consumers must not assume it is globally valid. The internal-only structs are unavailable outside `__INSIDE_CYGWIN__`.

Test/build signals: Build should verify include order provides `cygpsid` and Windows account types. Runtime lookup tests by SID/name/id/full account exercise the dispatch contract indirectly through passwd/group queries.
