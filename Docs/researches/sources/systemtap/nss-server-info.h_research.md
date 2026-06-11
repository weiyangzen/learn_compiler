# Research: sources/systemtap/nss-server-info.h

Source group: `group-007653-02616e123db3`
Grouped report: `Docs/researches/groups/group-007653-02616e123db3_research.md`

## `sources/systemtap/nss-server-info.h`
Purpose: public declaration surface for compile-server discovery/trust functionality under `HAVE_NSS`.

Important symbols/configuration:
- Exit/error codes: `NSS_SUCCESS`, `NSS_GENERAL_ERROR`, `NSS_CA_CERT_INVALID_ERROR`, `NSS_SERVER_CERT_EXPIRED_ERROR`.
- `compile_server_info` struct declaration mirrors the implementation and exposes comparison/query helpers.
- Exposes trust/status entry points: `nss_client_query_server_status()`, `nss_client_manage_server_trust()`, `nss_trustNewServer()`.
- Exposes server list acquisition/filter/merge APIs and DB helpers like `global_client_cert_db_path()`, `signing_cert_db_path()`, `get_server_info_from_db()`.

Dependencies:
- Pulls in `session.h`, `csclient.h`, `cscommon.h`; depends on NSS types such as `SECStatus`, `CERTCertificate`, `PRNetAddr`.

Integration role:
- Serves as the interface between command/session code and the NSS-aware server discovery implementation.
- Encodes the main data model (`compile_server_info`) shared across discovery, trust management, and backend connection code.

Risks:
- Header exposes many low-level list-manipulation functions, so callers can easily depend on merge/filter subtleties.
- API is conditionally compiled away with `HAVE_NSS`; callers must be guarded consistently.

Study notes:
- This is the minimal map of the feature area: start with `compile_server_info`, then the `nss_get_*` and `nss_keep_*` families to understand data flow.
