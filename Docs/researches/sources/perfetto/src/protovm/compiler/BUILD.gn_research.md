# Research: sources/perfetto/src/protovm/compiler/BUILD.gn

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/protovm/compiler/BUILD.gn`
Builds the ProtoVM compiler library, host executable, embedded descriptors, and compiler unit tests. Dependencies show the compiler consumes compile-config protos, emits VM program protos, parses textproto, and uses trace-processor descriptor utilities. Multiple embedded descriptors are generated for trace, winscope, compile config, and VM program schemas. Integration role is host-side compilation tooling rather than runtime VM execution.
