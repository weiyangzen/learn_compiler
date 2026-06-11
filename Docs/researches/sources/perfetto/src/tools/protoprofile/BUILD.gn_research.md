# Research: sources/perfetto/src/tools/protoprofile/BUILD.gn

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/tools/protoprofile/BUILD.gn`
- GN build definition for the host-side `protoprofile` tool and its shared `common` source set.
- Important configuration: `perfetto_host_executable("protoprofile")`, `testonly = true`, shared deps on trace descriptor/proto-profiler utilities and pprof zero-copy proto output.
- Dependencies: `trace_processor` utility libraries, generated `trace.descriptor`, pprof pbzero target.
- Integration role: wires the tool into Perfetto host builds; this is tooling, not production runtime.
- Risks/study notes: `testonly = true` means availability is constrained to test/tooling builds.
