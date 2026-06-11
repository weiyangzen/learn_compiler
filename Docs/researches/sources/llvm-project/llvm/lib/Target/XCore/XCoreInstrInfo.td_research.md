# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreInstrInfo.td

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreInstrInfo.td`
This is the core TableGen description of XCore’s ISA, custom DAG nodes, pseudo-instructions, operand predicates/transforms, instruction templates, and selection patterns. Important pieces include custom SDNodes such as `XCoreBranchLink`, `XCoreRetsp`, `XCoreBR_JT`, `XCoreStwsp`/`XCoreLdwsp`; PatLeaf constraints like `immU6`, `immU16`, `immMskBitp`; pseudo ops like `LDWFI`/`STWFI`/`SELECT_CC`; and large pattern blocks for loads/stores, branches, selects, setcc, and peepholes. It integrates instruction selection, MC encoding metadata, asm printing/parsing, and generated headers like `XCoreGenInstrInfo.inc`/`XCoreGenSDNodeInfo.inc`. Risks/study notes: many legality rules live here rather than in C++, so branch/select behavior and immediate encoding limits are easiest to study from this file; several comments note CP/DP physical-register usage is intentionally omitted from patterns to avoid optimization inhibition.
