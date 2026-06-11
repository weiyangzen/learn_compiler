# Research: sources/systemtap/client-nss.cxx

Source group: `group-007646-ae73802c43ed`
Grouped report: `Docs/researches/groups/group-007646-ae73802c43ed_research.md`

## `sources/systemtap/client-nss.cxx`
- Purpose: implements the NSS/NSPR-based compile-server client backend used to package a local request, discover/select servers, establish an SSL connection, send the request archive, receive a response archive, and unpack it.
- Important symbols:
  - `preferred_order(...)` sorts `compile_server_info` entries via `operator<`.
  - `connectionState_t` carries hostname, resolved address, request/response paths, and trust mode into NSS callbacks.
  - `badCertHandler(...)` customizes certificate failure handling:
    - accepts `SSL_ERROR_BAD_CERT_DOMAIN` after warning and listing SAN DNS names,
    - optionally trusts unknown/invalid issuers for `"session"` or `"permanent"` modes via `nss_trustNewServer(...)`,
    - rejects other failures.
  - `setupSSLSocket(...)`, `do_connect(...)`, `handle_connection(...)`, `client_connect(...)` form the transport path.
  - `nss_client_backend` methods manage request assembly (`add_protocol_version`, `add_sysinfo`, `include_file_or_directory`, `add_cmd_arg`, localization/MOK files), packaging (`package_request`), server selection (`find_and_connect_to_server`, `compile_using_server`), response extraction (`unpack_response`), and explicit trust enrollment (`trust_server_info`).
- Dependencies/configuration:
  - Entire translation unit is compiled only under `#if HAVE_NSS`.
  - Uses NSS/NSPR (`ssl.h`, `nss.h`, `PR_*`, `SSL_*`, `CERT_*`), libc/POSIX I/O, and SystemTap-local helpers from `session.h`, `cscommon.h`, `csclient.h`, `nsscommon.h`, `staputil.h`.
  - `HAVE_AVAHI` only guards extra includes here; no visible Avahi logic in this file.
  - External tools are required at runtime: `zip`, `unzip`, `sed`, invoked through `stap_system(...)`.
- Integration role:
  - Bridges `systemtap_session` state to remote compile-server execution.
  - Builds a temp-tree request layout using symlinks and per-argument `argvN` files, zips it, uploads it, then exposes the returned tempdir contents back into the local session tempdir via symlinks.
  - Server selection is layered: specified servers -> online servers -> compatibility/signing filters -> ordered connection attempts across private then public cert DBs.
- Risks:
  - `handle_connection(...)` sends file size as `PRInt32`; very large request archives could overflow/truncate protocol size signaling.
  - `handle_connection(...)` allocates `readBuffer` before opening the output file and returns on open failure without freeing it.
  - Version checks use string comparison (`server_version < "1.6"`), which is fragile for multi-digit protocol components unless `server_version` has custom ordering elsewhere.
  - Security posture intentionally weakens hostname verification: `SSL_ERROR_BAD_CERT_DOMAIN` is downgraded to a warning if the cert is otherwise trusted.
  - Packaging/unpacking depends on shell tools and shell command construction; quoting is used for `zip`, but this remains an external-process boundary worth auditing.
- Study notes:
  - Read this alongside the definitions of `compile_server_info`, `client_backend`, `stap_system`, `nssInitContext`, and `nss_*server_info` helpers to understand discovery, trust DB layout, and request directory schema.
  - The retry logic distinguishes transient reset, expired cert, and invalid CA; that error taxonomy likely matters to CLI UX and automation.
