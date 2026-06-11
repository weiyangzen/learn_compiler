# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/type-inference.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/type-inference.td`
Purpose: checks combiner type inference debug output under `-gicombiner-debug-typeinfer`, especially equivalence-class formation across defs, immediates, temp regs, and variadic outs. Integration role is validating inference before emission; study the `Final Type Equivalence Classes` and `INFER:` lines, since the main risks are wrong preference for def types and missing propagation into synthesized apply temps.
