# Research: sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/LegalizerHelperTest.cpp

Source group: `group-007233-eef51c251255`
Grouped report: `Docs/researches/groups/group-007233-eef51c251255_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/LegalizerHelperTest.cpp`
- Purpose: large transformation-spec suite for `LegalizerHelper`, validating scalar/vector widening, narrowing, lowering, bitcasting, element-count changes, and libcall lowering by matching exact post-legalization MIR.
- Important symbols/configuration: `DummyGISelObserver`, `DefineLegalizerInfo(...)`, `AInfo`, `LegalizerHelper`, `LostDebugLocObserver`, `CheckMachineFunction`; legality is declared inline per test with the rule-builder DSL, then helper entrypoints such as `lower`, `widenScalar`, `narrowScalar`, `fewerElementsVector`, `moreElementsVector`, `bitcast`, and `libcall` are invoked directly.
- Major covered areas: rotate lowering, bit-count ops (`CTLZ`/`CTTZ`/`CTPOP` variants), overflowing add/sub and carry/borrow forms, min/max/select lowering, merge/unmerge/insert/extract/freeze/phi/vector reshaping, libcall ABI formation for integer and FP ops, pointer/int mixed cases, and crash-regression tests for extended `LLT`.
- Dependencies/integration: sits between declarative legality (`LegalizerInfo`) and the full legalizer driver; also touches libcall lowering and target ABI details through register expectations like `$w0`, `$x0`, `$s0`, `$d0`, `$q0`, so it doubles as binary-interface coverage.
- Risks: the file is intentionally MIR-shape-sensitive, so harmless internal rewrites can break tests; libcall tests mostly verify call formation and argument/result registers, not full semantic correctness; some tests construct only the minimum operand patterns needed to exercise a codepath, so they may miss validation bugs outside the helper path they target.
- Study notes: best read as a catalog of legalization strategies. Group the file into “scalar size changes,” “vector element-count changes,” “opcode lowerings,” and “libcall lowering,” then map each test to the helper method it exercises.
