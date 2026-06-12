# Research: sources/newlib-cygwin/winsup/cygwin/advapi32.cc

## Purpose
`advapi32.cc` provides nontrivial Cygwin implementations of selected Advapi32-style APIs using lower-level NTDLL calls. It avoids depending on opaque or less direct Win32 wrappers when the NT native operation is clear.

## Important APIs/Data Structures
The file implements `RevertToSelf`, `DuplicateTokenEx`, `ImpersonateLoggedOnUser`, and `ImpersonateNamedPipeClient`. It uses `DEFAULT_NTSTATUS_TO_BOOL_RETURN`, `NtSetInformationThread`, `NtDuplicateToken`, `NtQueryInformationToken`, `NtFsControlFile`, `SECURITY_QUALITY_OF_SERVICE`, `OBJECT_ATTRIBUTES`, token types, and `FSCTL_PIPE_IMPERSONATE`.

## Control Flow
`RevertToSelf` clears the current thread impersonation token. `DuplicateTokenEx` builds security quality-of-service and object attributes from caller inputs and duplicates the token. `ImpersonateLoggedOnUser` queries the token type; if it is primary, it duplicates it into an impersonation token with required rights, then sets the thread impersonation token and closes the temporary token. `ImpersonateNamedPipeClient` sends the pipe impersonation FSCTL to the pipe handle. Each path converts failing `NTSTATUS` to a DOS error and returns a BOOL.

## Dependencies
The file depends on `winsup.h`, `winioctl.h`, `shared_info.h`, `ntdll.h`, NTDLL native APIs, and Windows security/token types.

## Integration Points
Cygwin runtime code and cygserver transport/security paths can use these Advapi32-compatible functions while staying on native NT calls. `transport_pipes.cc` server-side impersonation calls the named-pipe impersonation API declared here in the Cygwin environment.

## Risks
Token impersonation is security-critical; incorrect access masks, token-type conversion, or object attributes could weaken or break impersonation. The macro returns immediately, so future modifications must preserve local cleanup before using it.

## Test/Build Signals
Signals include successful impersonation/revert tests, duplicated token behavior for primary and impersonation tokens, named-pipe client impersonation, and correct `GetLastError` mapping for NT failures.
