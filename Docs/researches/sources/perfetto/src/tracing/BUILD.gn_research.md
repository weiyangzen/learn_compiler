# Research: sources/perfetto/src/tracing/BUILD.gn

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/tracing/BUILD.gn`
- Purpose: top-level build graph for Perfetto client tracing API, backends, integration tests, benchmarks, and shared/common components.
- Important configuration: `group("client_api")` chooses real or fake system backend depending on `enable_perfetto_ipc`; `client_api_without_backends` explicitly `assert_no_deps = [ "service" ]`; `in_process_backend`, `system_backend`, `benchmarks`.
- Dependencies: public tracing headers, config/trace protos, base, tracing core/service/ipc.
- Integration role: enforces architectural layering between API surface, backend implementations, and service-side code.
- Risks: feature flags materially change dependency graph and dead-code-elimination assumptions; `client_api_no_backends_compile_test` exists specifically to catch layering leaks.
