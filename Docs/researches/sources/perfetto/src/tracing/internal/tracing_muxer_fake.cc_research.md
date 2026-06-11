# Research: sources/perfetto/src/tracing/internal/tracing_muxer_fake.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/internal/tracing_muxer_fake.cc`
Purpose: always-failing muxer used before tracing initialization. Every API funnels to `FailUninitialized()` and aborts with a clear message.

Important symbols/config: `TracingMuxerFake::instance`, nested `FakePlatform::instance`, and overrides for datasource registration, writer creation, interceptor registration, trigger activation, and platform services. Dependencies are the real muxer base class and fatal logging.

Integration/risk notes: this avoids null checks in hot paths by providing a non-null object with fail-fast semantics. Any call into this file indicates initialization-order misuse rather than a recoverable runtime condition.
