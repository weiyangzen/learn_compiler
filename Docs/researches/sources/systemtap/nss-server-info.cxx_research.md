# Research: sources/systemtap/nss-server-info.cxx

Source group: `group-007653-02616e123db3`
Grouped report: `Docs/researches/groups/group-007653-02616e123db3_research.md`

## `sources/systemtap/nss-server-info.cxx`
Purpose: implements compile-server discovery, selection, trust management, and cacheing for the SystemTap client when `HAVE_NSS` is enabled; optionally augments discovery with Avahi (`HAVE_AVAHI`) and supports HTTP-backed server handling via the selected `client_backend`.

Important symbols/configuration:
- `compile_server_info`: carries `host_name`, `unresolved_host_name`, `PRNetAddr address`, `port`, `fully_specified`, `version`, `sysinfo`, `certinfo`, `mok_fingerprints`. Methods define emptiness/completeness, host rendering, equality, and version-based ordering.
- `compile_server_cache`: per-session cache of `default/specifed/trusted/signing/online/all` server lists plus DNS resolution cache.
- Query mask enum `compile_server_properties` and helpers `default_server_spec()`, `server_spec_to_pmask()`, `get_server_info()`.
- Trust APIs: `nss_client_manage_server_trust()`, `add_server_trust()`, `revoke_server_trust()`, `get_server_info_from_db()`, `nss_trustNewServer()`.
- Discovery/filter APIs: `nss_get_specified_server_info()`, `nss_get_all_server_info()`, `nss_get_or_keep_*()` variants, `nss_add_server_info()`, `nss_keep_common_server_info()`, `nss_keep_server_info_with_cert_and_port()`.
- Parsing/resolution helpers: `isIPv6()`, `isIPv4()`, `isCertSerialNumber()`, `isDomain()`, `resolve_host()`.

Dependencies:
- Internal headers: `session.h`, `cscommon.h`, `csclient.h`, `client-nss.h`, `staputil.h`, `stap-probe.h`, `nsscommon.h`.
- NSS/NSPR: certificate DB access, networking address types, SSL policy, error reporting.
- Avahi: LAN discovery of `_stap._tcp` services and TXT records (`sysinfo`, `certinfo`, `version`, `mok_info`).
- libc/networking: `getaddrinfo`, `getnameinfo`, `glob`, `chmod`, socket structs.

Integration role:
- Converts user-facing options such as `--use-server`, `--trust-servers`, and status queries into concrete server records.
- Merges information from three sources: explicit specs, Avahi online discovery, and NSS certificate databases.
- Applies compatibility filtering against `systemtap_session` fields like `kernel_release`, `architecture`, `privilege`, `mok_fingerprints`, and backend choice.
- Maintains deduplicated, progressively enriched server records across the session.

Risks:
- Global NSS lifecycle is delicate; repeated init/shutdown paths and mixed read-only/read-write modes are easy to misuse.
- `nssInitContext()` flag handling in `nsscommon.cxx` affects callers here; read/write semantics should be checked end to end.
- Equality/merge logic intentionally tolerates partial records; useful for discovery, but duplicate collapse may hide conflicting data.
- Avahi timeout is fixed at 0.5s, so discovery may miss slow responders.
- Link-local IPv6 scope handling is fragile; code preserves `scope_id`, but incomplete input still causes connection failures.
- Some parser logic is permissive, especially `isDomain()` and cert-serial parsing, so malformed inputs may classify unexpectedly.

Study notes:
- The most important control flow is: parse server spec -> resolve/augment -> merge with known servers -> filter by trust/online/compatible/signing.
- `fully_specified` mainly means “safe to contact directly” rather than “all metadata known”.
- Online discovery and trust DB lookup are cached in `systemtap_session::server_cache`; repeated queries are intended to be cheap.
- Version preference is descending via `compile_server_info::operator<`, using `cs_protocol_version`.
