# Research: sources/systemtap/stap-serverd.cxx

Source group: `group-007662-631571065ca1`
Grouped report: `Docs/researches/groups/group-007662-631571065ca1_research.md`

## `sources/systemtap/stap-serverd.cxx`
- Purpose: SSL/NSS-based compile server daemon for SystemTap. It accepts a zipped client request over NSPR/NSS sockets, unpacks it, runs the `stap` translator, optionally signs modules, repackages the response, and sends it back.
- Important symbols/config:
  - Global server config: `port`, `max_threads`, `max_uncompressed_req_size`, `max_compressed_req_size`, `cert_db_path`, `kernel_build_tree`, `arch`, `keep_temp`, `mok_path`.
  - CLI parsing in `parse_options()` supports `--port`, `--ssl`, `--log`, `--max-threads`, request size limits, and stap passthrough options (`-a/-B/-D/-I/-R/-r`).
  - Request pipeline: `readDataFromSocket()` -> unzip -> `handleRequest()` -> zip -> `writeDataToSocket()`.
  - NSS/socket setup: `setupSSLSocket()`, `server_main()`, `listen()`.
  - Optional service advertisement: `advertise_presence()`/`unadvertise_presence()` via Avahi, plus MOK directory watching via `inotify`.
- Dependencies:
  - Internal: `staputil.h`, `nsscommon.h`, `cscommon.h`, `cmdline.h`.
  - External libs/APIs: NSPR/NSS, pthreads/semaphores, POSIX spawn, Avahi/inotify when enabled.
  - External tools invoked at runtime: `unzip`, `zip`, `sed`, `rm`.
- Integration role:
  - Sits between remote clients and the local SystemTap translator.
  - Reconstructs client argv from request files (`argvN`), passes locale env through `get_stap_locale()`, handles secure-boot signing and MOK exchange, and records protocol `version`/`rc` in the response tree.
- Risks:
  - `handle_connection()` detaches `pthread_self()` whenever `max_threads > 0`; if `pthread_create()` fails and the accept thread falls back to direct execution, the accept thread detaches itself.
  - Signal handler `handle_interrupt()` mutates/logs through non-async-signal-safe paths.
  - `filter_response_file()` shells out to `sed` with unescaped path content; unusual characters in paths can break filtering.
  - `check_uncompressed_request_size()` depends on parsing `unzip -Zt` token positions, which is format-fragile.
  - Heavy mutable global state plus semaphore/value polling makes shutdown/concurrency behavior subtle.
- Study notes:
  - Focus on `handleRequest()` for protocol behavior and signing logic.
  - `getRequestedPrivilege()` reuses shared stap option tables from `cmdline.h`, which is how server and translator privilege parsing stay aligned.
  - Cert rotation is handled by letting `accept_connections()` exit when `CERT_VerifyCertNow()` fails, then restarting from `listen()`.
