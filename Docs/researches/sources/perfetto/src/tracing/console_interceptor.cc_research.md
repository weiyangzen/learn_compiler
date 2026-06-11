# Research: sources/perfetto/src/tracing/console_interceptor.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/tracing/console_interceptor.cc`
- Purpose: interceptor that decodes track events into human-readable console output with optional ANSI coloring, timestamps, track labels, and debug annotations.
- Important symbols: color helpers (`ConsoleColor`, `kTurboColors`, `HueToRGB`, `CounterToHue`); `ConsoleInterceptor::Delegate`; `Register`, `OnSetup`, `OnStart`, `OnTracePacket`, `Printf`, `Flush`, `PrintDebugAnnotations`, `PrintDebugAnnotationValue`.
- Dependencies: interceptor framework, `TrackEventStateTracker`, console config generated protos, file I/O, ANSI-capable terminals.
- Integration role: alternate sink for tracing sessions, transforming pbzero packets into live textual diagnostics rather than buffered trace storage.
- Risks: output formatting is stateful and thread-local; buffer overflow path flushes and then prints directly to a `FILE*`; testing hook `g_output_fd_for_testing` is global; recursive debug annotation printing can expand arbitrarily nested data.
- Study notes: colors depend on TTY unless overridden by config. Track labels come from name, `pid:tid`, pid-only, or UUID fallback.
