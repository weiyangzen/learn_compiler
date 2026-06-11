# Research: sources/perfetto/include/perfetto/tracing/interceptor.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/interceptor.h`
- Purpose: public interceptor API that reroutes `TracePacket` output from a data source into a custom sink instead of the normal Perfetto service.
- Important symbols: `InterceptorBase`, nested `ThreadLocalState`, lifecycle hooks `OnSetup/OnStart/OnStop`, templated `Interceptor<InterceptorType>`, `ThreadLocalStateArgs`, `InterceptorContext`, `Register()`, `TracePacketCallbackArgs`.
- Dependencies/integration: ties interceptor instances to `internal::DataSourceStaticState`, uses `LockedHandle` plus `std::recursive_mutex` for safe per-instance access, and exposes packet bytes as `protozero::ConstBytes`.
- Risks/study notes: `OnTracePacket` is static and may run on any thread; per-instance access requires locking and should be sparse. TLS allocation is skipped when `InterceptorType::ThreadLocalState` is unchanged from the base. Registration builds three callbacks: interceptor factory, TLS factory, and packet callback.
