# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-rdrand.s

Source group: `group-007132-ac200c07026a`
Grouped report: `Docs/researches/groups/group-007132-ac200c07026a_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-rdrand.s`
- Purpose: validates `rdrand` instruction-table entries for 16/32/64-bit destinations.
- Important configuration: despite the Sandy Bridge path, the `RUN` line targets `-mcpu=ivybridge`, which is the key visible detail. All forms are marked side-effectful, `1` uOp, `100` latency, `0.33` throughput.
- Dependencies and integration: depends on Ivy Bridge-specific instruction availability/modeling and on resource accounting that spreads each instruction across `SBPort0`, `SBPort1`, and `SBPort5`.
- Risks: as with `resources-f16c.s`, the path/CPU mismatch can confuse maintenance. The fixed `100`-cycle latency is clearly a model abstraction; readers should not treat it as a hardware guarantee.
- Study notes: this file is mostly a sanity check that `rdrand` is recognized as a heavyweight, side-effectful instruction rather than a normal integer op.
