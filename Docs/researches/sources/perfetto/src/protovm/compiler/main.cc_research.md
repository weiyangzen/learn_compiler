# Research: sources/perfetto/src/protovm/compiler/main.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/compiler/main.cc`
- Purpose: CLI entrypoint for the ProtoVM compiler; loads `.proto` schemas, reads a `CompileConfig` textproto from stdin, emits binary `VmProgram` on stdout.
- Key symbols/config: `LoadDescriptors` builds a `FileDescriptorSet` including transitive imports via protobuf `Importer`; command line supports `-I/--proto_path` and positional proto files.
- Dependencies/integration: uses protobuf full runtime/importer, Perfetto file/getopt helpers, `protozero::MultiFileErrorCollectorImpl`, and `perfetto::protovm::Compiler`.
- Risks/study notes: at least one root proto is mandatory; errors are surfaced via stderr and exit code 1; descriptor collection deduplicates by file name only, so path aliasing behavior comes from protobuf importer resolution.
