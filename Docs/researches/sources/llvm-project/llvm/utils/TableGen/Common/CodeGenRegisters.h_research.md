# Research: sources/llvm-project/llvm/utils/TableGen/Common/CodeGenRegisters.h

Source group: `group-007277-6ef8f31caa08`
Grouped report: `Docs/researches/groups/group-007277-6ef8f31caa08_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenRegisters.h`

- Purpose: declares the full register-description model and analysis API used by TableGen backends.
- Important symbols:
  - `MaskRolPair`: one lane-mask transform step (`Mask` + rotate-left).
  - `CodeGenSubRegIndex`: name/namespace/range/composition/lane-mask state for a subregister index, including synthesized concatenations.
  - `CodeGenRegister`: physical-register model with explicit and derived subregs/superregs, alias graph, topological signature, register units, and per-unit lane masks.
  - `CodeGenRegisterClass`: class members, allocation orders, subclass/superclass relations, value types, size info, pressure/lane-mask metadata, and inferred-class provenance.
  - `CodeGenRegisterCategory`: lightweight grouping of register classes.
  - `RegUnit` and `RegUnitSet`: pressure/interference primitives.
  - `CodeGenRegBank`: owning container and builder for indices, registers, classes, categories, units, unit sets, synthesized defs, and all major queries/derivations.
- Dependencies: `CodeGenHwModes.h`, `InfoByHwMode.h`, LLVM ADTs, `LaneBitmask`, `SetTheory`, and TableGen `Record` APIs.
- Integration role: this header defines the interfaces later emitters use to inspect register topology, class algebra, pressure dimensions, lane coverage, and callee-save coverage.
- Risks:
  - The API mixes construction, mutation, and query responsibilities; callers must respect phase ordering (`computeSubRegs`, `computeDerivedInfo`, enum assignment, etc.).
  - Several containers preserve synthesized objects by pointer stability (`std::deque`, `std::list`); changing those storage types would be ABI/logic sensitive.
  - Some public methods expose internal invariants directly, for example `getRegUnits`, `getSubRegs`, `getSuperRegs`, and assume prior computation.
- Study notes:
  - The header makes the ownership model clear: `CodeGenRegBank` owns almost everything and hands out raw pointers whose lifetime matches the bank.
  - `Key` on `CodeGenRegisterClass` is central to deduplicating synthesized subclasses, especially when ignoring artificial members.
