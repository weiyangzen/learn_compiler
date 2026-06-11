# Research: sources/systemtap/csclient.h

Source group: `group-007647-dc95a6e314a3`
Grouped report: `Docs/researches/groups/group-007647-dc95a6e314a3_research.md`

## `sources/systemtap/csclient.h`
- Purpose: defines the compile-server client abstraction layer and the concrete client session class interface.
- Important symbols: abstract `client_backend` with methods for request assembly, transport, response unpacking, localization/MOK metadata, and NSS-specific trust hooks; `compile_server_client` with public `passes_0_4`; factory `nss_get_client_backend`.
- Dependencies: depends on `cscommon.h`, `nss-server-info.h`, and `systemtap_session` via included headers. NSS-only methods are conditionally present under `#if HAVE_NSS`.
- Integration role: isolates transport/protocol details from higher-level compile-server workflow. Backends are responsible for packaging semantics and trust decisions; `compile_server_client` owns orchestration against session state.
- Risks: `client_backend` has a non-virtual destructor even though it is used polymorphically, which is unsafe if deleted through a base pointer. `compile_server_client` stores a raw `client_backend*` with no visible ownership cleanup. `show_server_compatibility()` is declared but not implemented in the provided subset.
- Study notes: this header is the best map of what a backend must provide. Look here first when tracing how HTTP and NSS transports plug into the compile-server path.
