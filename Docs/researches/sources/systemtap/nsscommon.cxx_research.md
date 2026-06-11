# Research: sources/systemtap/nsscommon.cxx

Source group: `group-007653-02616e123db3`
Grouped report: `Docs/researches/groups/group-007653-02616e123db3_research.md`

## `sources/systemtap/nsscommon.cxx`
Purpose: shared NSS/NSPR support code for SystemTap certificate databases, logging, certificate generation/validation, trust import, file signing, and optional PEM/OpenSSL interop.

Important symbols/configuration:
- Path helpers: `server_cert_db_path()`, `local_client_cert_db_path()`, `add_cert_db_prefix()`. Prefix logic depends on NSS version and chooses `sql:` or `dbm:`.
- NSS lifecycle: `nssInitContext()`, `nssInit()`, `nssCleanup()`, `nssError()`, `nssPasswordCallback()`.
- Logging: `start_log()`, `log_ok()`, `log()`, `end_log()`.
- DB maintenance: `clean_cert_db()`, permission checks, `check_cert()`, `gen_cert_db()`.
- Certificate/key generation pipeline: `init_password()`, `generate_private_key()` (RSA 4096), `generate_cert_request()`, `create_cert()`, `sign_cert()`, `add_server_cert()`.
- Client trust import: `add_client_cert()`.
- Cert lookup/validation: `get_cert_list_from_db()`, `get_host_name()`, `cert_db_is_valid()`, `cert_is_valid()`.
- File signing: `sign_file()`.
- Utility: `PR_Read_Complete()`, `read_cert_info_from_file()`.
- `HAVE_HTTP_SUPPORT` block adds NSS-to-PEM conversion and SAN matching via OpenSSL.

Dependencies:
- NSS/NSPR/SSL/CERT/PK11 APIs dominate the file.
- `staputil.h` supplies filesystem helpers and home-directory lookup.
- Optional OpenSSL is only used for PEM conversion/SAN inspection for HTTP support.

Integration role:
- This is the cryptographic substrate beneath `nss-server-info.cxx` and likely server-side certificate management code.
- Provides both operational primitives (initialize NSS, add a cert, sign a file) and policy decisions (default DB paths, certificate nicknames, acceptable cert usages).
- Bridges NSS DB state with filesystem layout and SystemTap-specific certificate conventions.

Risks:
- `nssInitContext()` sets `PRUint32 flags = (readWrite ? NSS_INIT_READONLY : 0) ...`; that looks inverted relative to the parameter name and deserves verification.
- There is debug logging to `/tmp/nssinit.log` inside `nssInitContext()`, which is unexpected in production code and may leak environment/path information.
- Permission checks target legacy DB filenames `cert8.db`, `key3.db`, `secmod.db`, while newer NSS SQL DBs use different filenames; this may age badly with `sql:` prefixed DBs.
- NSS shutdown is global/forceful; mixed callers must coordinate carefully.
- Certificate generation hardcodes RSA 4096 and specific trust strings; any protocol/crypto policy change must update multiple call sites.
- Manual memory ownership is dense: arenas, CERT objects, slots, and SECItems are managed through many error branches.

Study notes:
- The key mental model is “SystemTap stores its own NSS DBs and self-manages both server and client trust”.
- `server_cert_nickname()` returning `"stap-server"` is a central convention reused across DB lookup/import.
- `create_cert()` adds SAN DNS names and NSS cert-type extensions for SSL server and object signing, which explains why the same cert participates in both transport trust and module-signing workflows.
- `read_cert_info_from_file()` computes a SHA-256 fingerprint from DER bytes, not the legacy NSS serial format used elsewhere; do not conflate those identifiers.
