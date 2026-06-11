# Research: sources/perfetto/src/protovm/compiler/compiler_unittest.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/protovm/compiler/compiler_unittest.cc`
Golden-style tests validate that high-level compile configs produce expected `VmProgram` textproto. The fixture loads the VM program descriptor to normalize emitted binary back to canonical text, then compiles against combined trace and winscope descriptors. Coverage includes `set`, `del` variants, merge/recursive merge, keyed merge, `enter_scope`, abort-level translation, empty paths, extension-field resolution, and invalid field-name errors. This is the best visible spec for compiler lowering behavior and demonstrates that descriptor-based name resolution extends across multiple descriptor sets.
