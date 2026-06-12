# Research: sources/newlib-cygwin/winsup/cygserver/setpwd.cc

## Purpose
`setpwd.cc` handles cygserver requests to store or remove the current user's password in Windows LSA private data. It performs the sensitive operation in the server after authenticating the caller through named-pipe impersonation.

## Important APIs/Data Structures
The file defines `client_request_setpwd` and its `serve` method. It uses `_parameters.in.passwd`, `TOKEN_USER`, `UNICODE_STRING`, `LSA_OBJECT_ATTRIBUTES`, and the Cygwin LSA key prefix `CYGWIN_LSA_KEY_PREFIX`.

## Control Flow
`serve` validates the fixed input size, clears the response body, impersonates the client, opens the thread token for reading, extracts the token user SID, reverts to self, and opens the local LSA policy with `POLICY_CREATE_SECRET`. It converts the SID to a Unicode string, appends it to the Cygwin LSA key prefix, initializes the input password as a Unicode string, and calls `LsaStorePrivateData`. Empty password data removes the private data entry. The password buffer is securely zeroed after storage if non-empty.

## Dependencies
The implementation depends on `ntsecapi.h`, `ntdll.h`, token helper `get_token_info`, transport impersonation, and `cygserver_setpwd.h`.

## Integration Points
`CYGSERVER_REQUEST_SETPWD` dispatches here from `client.cc`. It supports Cygwin authentication/password-cache behavior that cannot be handled safely by an unprivileged or non-impersonated caller.

## Risks
The function is security-sensitive: token identity, LSA policy rights, and key derivation must remain correct. The local stack buffers for SID and key name assume bounded SID string sizes. Error codes mix Win32-converted NTSTATUS values with errno-style request errors.

## Test/Build Signals
Useful tests store and remove a password for the current user, verify failure without impersonation rights, and check that empty data succeeds even when the LSA object does not exist.
