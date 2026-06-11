# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/zero-reg.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/zero-reg.td`
Purpose: tests zero-register defaults inside a predicate operand used in GlobalISel selection. Important symbols are `pred`, `PredI`, `INST`, and the load pattern; dependencies are GlobalISel test includes and custom register class setup (`PR32`). Integration role: verifies `zero_reg` is emitted as `NoRegister`, preserving merged memory operands and normal type/regbank checks. Risk/study note: demonstrates the emitter’s representation of architectural “zero” defaults when no real physical zero reg is modeled.
