# Research: sources/perfetto/src/trace_processor/util/descriptors_unittest.cc

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/descriptors_unittest.cc`
Purpose: exercises `DescriptorPool::AddFromFileDescriptorSet` around extension re-declaration compatibility, especially structural equality of message/enum types. Important helpers synthesize descriptor sets with nested messages, cyclic messages, enum renames, supersets, and scalar wire-type changes using `protos::pbzero::FileDescriptorSet`. Integration role is regression coverage for tricky extension merge semantics; tests assert acceptance of renames/supersets/same-wire-type scalar changes and rejection of incompatible fundamental or structural changes. Study note: the tests document the intended compatibility contract more clearly than the header, especially symmetry of superset acceptance and cycle-guard expectations.
