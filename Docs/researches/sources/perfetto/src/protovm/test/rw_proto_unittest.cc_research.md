# Research: sources/perfetto/src/protovm/test/rw_proto_unittest.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/test/rw_proto_unittest.cc`
- Purpose: comprehensive behavior suite for mutable state editing and serialization.
- Key symbols: covers `HasField`, all navigation modes, delete, merge, set, iteration, byte-backed lazy decomposition, invalid cursor use after delete, and several TODO-documented edge cases.
- Dependencies/integration: uses real `Allocator`, `RwProto`, generated test protos, and sample packets.
- Risks/study notes: tests document current limitations clearly: keyed access makes indexed access incompatible, deleting from indexed repeated fields creates holes semantically but serialization collapses via map iteration, arbitrary insert positions are forbidden, and bytes-backed nodes are lazily decomposed on demand.
