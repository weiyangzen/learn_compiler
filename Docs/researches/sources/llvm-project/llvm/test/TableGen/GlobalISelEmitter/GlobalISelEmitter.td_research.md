# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/GlobalISelEmitter.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/GlobalISelEmitter.td`
Purpose: large end-to-end golden test for `-gen-global-isel`, covering selector boilerplate, type-object emission, feature bitsets, complex matchers, custom renderers, defaults, intrinsics, loads, leaf predicates, COPY_TO_REGCLASS, pointer typing, commutativity, and match-table optimization. Integration role is umbrella coverage for the emitter and optimizer; the main study targets are the emitted helper tables/functions and the per-rule `GIM_*`/`GIR_*` sequences, because regressions here usually surface as wrong opcode grouping, feature gating, operand tying, or renderer plumbing.
