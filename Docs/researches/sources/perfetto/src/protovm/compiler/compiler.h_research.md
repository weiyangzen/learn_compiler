# Research: sources/perfetto/src/protovm/compiler/compiler.h

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/protovm/compiler/compiler.h`
Declares `Compiler` as a thin orchestration layer around `DescriptorPool` and `InstructionEmitter`. `Compile()` takes raw config textproto and descriptor bytes; helper methods parse command variants and convert repeated string fields into path vectors via `ParsePath`. Important aliases tie compile-time abort levels and cursor enums directly to pbzero-generated VM proto enums. Study note: this header makes clear the compiler is schema-driven and does not hardcode field ids itself.
