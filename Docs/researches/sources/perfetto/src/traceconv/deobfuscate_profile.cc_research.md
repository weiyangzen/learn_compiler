# Research: sources/perfetto/src/traceconv/deobfuscate_profile.cc

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/traceconv/deobfuscate_profile.cc`
- Purpose: emits deobfuscation packets derived from a ProGuard map path rather than consuming trace input directly.
- Key flow: ignores `input`, fetches map path via `profiling::GetPerfettoProguardMapPath()`, logs and returns `1` if absent, then streams packets produced by `ReadProguardMapsToDeobfuscationPackets` into `output`.
- Dependencies/integration: uses profiling/deobfuscation helpers, file utilities, and traceconv utils namespace placement `perfetto::trace_to_text`.
- Risks/study notes: function signature suggests stream-to-stream conversion, but current implementation is environment-driven and ignores the input stream entirely; failure reporting is integer exit-code style, not `Status`.
