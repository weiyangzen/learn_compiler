# Research: sources/perfetto/src/tools/protoprofile/main.cc

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/tools/protoprofile/main.cc`
- Reads a binary Perfetto trace, profiles per-field serialized sizes using descriptor-driven traversal, and emits a pprof-compatible profile.
- Important symbols: `PprofProfileComputer`, `InternString`, `InternLocation`, `Compute`, CLI `Main`.
- Dependencies: `trace_processor::DescriptorPool`, `SizeProfileComputer`, generated `kTraceDescriptor`, pbzero pprof writer, Perfetto file/logging utilities.
- Integration role: analysis/debug tool for understanding proto size hotspots in traces.
- Risks/study notes: hardcodes message type `.perfetto.protos.Trace`; profile state (`strings_`, `locations_`) lives on the computer object and is not reset inside `Compute`, so reuse across multiple traces would accumulate interned state.
