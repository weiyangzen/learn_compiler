# Research: sources/newlib-cygwin/winsup/cygwin/setlsapwd.cc

## Purpose
This file stores or removes a Cygwin user's password in Windows LSA private data. It first attempts direct local LSA access and, for the current user when local access is unavailable, falls back to a cygserver password-setting request.

## Important APIs/data structures
- Main API: `setlsapwd(const char *passwd, const char *username)`.
- `client_request_setpwd` marshals a bounded `UNICODE_STRING` password into a `CYGSERVER_REQUEST_SETPWD` request.
- LSA key names are built from `CYGWIN_LSA_KEY_PREFIX` plus a Windows SID string.
- Temporary password storage uses `sys_mbstowcs_alloc`; sensitive buffers are cleared with `RtlSecureZeroMemory`.

## Control flow
If a username is supplied, the function resolves it with `internal_getpwnam`, converts it to a SID, and builds the LSA key for that user. Without a username it uses the current cygheap user SID. It converts the password to a Unicode string; a null or empty password becomes a request to remove the private data entry.

The function attempts to open an LSA policy with `POLICY_CREATE_SECRET` and calls `LsaStorePrivateData`. Success, or removal of a missing entry, returns zero. On LSA failure it maps the NT status to errno. If local LSA open fails and no username was specified, it sends the cygserver request. Before returning, any allocated password buffer is securely zeroed and freed.

## Dependencies
The implementation depends on Cygwin user/security infrastructure (`cygheap->user`, `cygsid`, `internal_getpwnam`, `security.h`), LSA/NT APIs (`LsaStorePrivateData`, policy helpers, `ntsecapi.h`, `ntdll.h`), cygserver request definitions (`cygserver_setpwd.h`), and multibyte/wide conversion helpers.

## Integration points
This is part of Cygwin's credential management path. It integrates with Windows account SID resolution, Cygwin's current-user heap state, LSA secret storage, and cygserver privilege delegation for non-admin current-user password updates.

## Risks
Password handling is security-sensitive: buffer length truncation is intentional but must stay bounded, and every allocated secret must be zeroed before free. The cygserver fallback only applies when operating on the current user, so callers expecting arbitrary-user delegation may fail. Incorrect SID/key construction can store credentials under the wrong LSA secret. Error mapping from LSA or cygserver is important for callers to distinguish permission, missing user, and conversion failures.

## Test/build signals
Validation should cover storing, updating, and deleting the current user's LSA password, trying an explicit valid and invalid username, running as admin and non-admin to exercise local and cygserver paths, empty password removal, long password truncation boundaries, and secure cleanup under failure paths. Build signals include availability of LSA headers and matching cygserver request structures.
