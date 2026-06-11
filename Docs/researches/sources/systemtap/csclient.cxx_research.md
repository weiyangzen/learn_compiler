# Research: sources/systemtap/csclient.cxx

Source group: `group-007647-dc95a6e314a3`
Grouped report: `Docs/researches/groups/group-007647-dc95a6e314a3_research.md`

## `sources/systemtap/csclient.cxx`
- Purpose: implements the compile-server client flow for passes 0-4: package a request, send it to a server backend, unpack the result, and materialize returned artifacts such as kernel modules and signing certs.
- Important symbols: `nss_get_client_backend`, `compile_server_client::passes_0_4`, `initialize`, `create_request`, `process_response`, `add_cmd_args`, and `add_localization_variables`. `passes_0_4` is the orchestration entrypoint.
- Dependencies: includes both backend headers (`client-nss.h` and optionally `client-http.h` under `HAVE_HTTP_SUPPORT`), plus `session.h`, `cscommon.h`, `staputil.h`, and probe instrumentation macros from `stap-probe.h`. Runtime uses `glob`, `times`, `gettimeofday`, filesystem helpers, and environment variables.
- Integration role: bridges CLI/session state to an abstract `client_backend`. It serializes script input, include paths, server args, script args, sysinfo, locale variables, and MOK fingerprints. On response, it reads an `rc` file, locates returned `.ko` modules, sets `s.module_name`, handles uprobes path differences by server protocol version, copies MOK certs, and flushes server stdout/stderr to local streams.
- Risks: `backend` is heap-allocated but never visibly deleted here. Version handling uses string comparison through `cs_protocol_version`; compatibility depends on that implementation. Response processing assumes particular directory layouts (`server/uprobes.ko` vs `uprobes/uprobes.ko`) and exactly one returned module. Error paths are mostly integer-return based, so partial state in `s` can persist.
- Study notes: the request package is built from already-filtered `s.server_args` rather than raw argv, so command-line sanitization likely happens earlier. STDIN script handling caches `cin` into `s.stdin_script`, which matters if reused across retries.
