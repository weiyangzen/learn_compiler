# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrFormats.td

Source group: `group-006549-676fceaee042`
Grouped report: `Docs/researches/groups/group-006549-676fceaee042_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrFormats.td`
Purpose: core TableGen format library for PowerPC instructions. It defines the reusable encoding skeletons that later `.td` files instantiate, including 32-bit, 64-bit/joined, prefixed, scalar, vector, VSX, MMA-adjacent, pseudo, and memory-op forms.

Important symbols/configuration:
- `class I` is the base 32-bit instruction record. It sets `Size = 4`, opcode placement, operand/asm/itinerary wiring, and several PowerPC-specific `TSFlags` bits.
- `TSFlags` packing is ABI/tooling-relevant: `PPC970_*` scheduling bits, `XFormMemOp`, `Prefixed`, `SExt32To64`, `ZExt32To64`, `MemriOp`. The file explicitly says these must stay aligned with `PPCInstrInfo.h`.
- `class I2` is the 64-bit “two joined instructions” encoding used for composite emissions; scheduling/classification comes from the first instruction.
- Form families cover ISA encoding layouts: `IForm`, `BForm*`, `SCForm`, `DForm*`, `DSForm_1`, `DXForm`, `DQ*`, many `XForm*`, `XX1/2/3/4Form`, `XLForm*`, `XFXForm*`, `XFLForm*`, `XSForm_1`, `XOForm*`, `AForm*`, `MForm*`, `MD/MDSForm`, `VA/VX/VXR`, `Z22/Z23`.
- Pseudo infrastructure: `PPCEmitTimePseudo`, `PPCCustomInserterPseudo`, `PPCPostRAExpPseudo`, `PseudoXFormMemOp`.

Dependencies/integration:
- Depends on LLVM TableGen base classes like `Instruction`, `InstrItinClass`, DAG patterns, and PowerPC-specific conventions such as `isRecordForm`, `isPPC64`, `PI`/prefixed handling elsewhere.
- Later files such as `PPCInstrFuture.td` and `PPCInstrHTM.td` build directly on these classes rather than spelling out raw bit layouts.
- Encodings here drive MC emission, asm parsing/printing, instruction selection patterns, scheduling metadata, and relation-model metadata via `BaseName`/`Interpretation64Bit`.

Risks:
- Bitfield mistakes are easy because many classes manually splice split operands (`XT{5}`, rotated `SPR`, scattered immediates, prefixed upper/lower halves).
- `RC` is sometimes declared only to satisfy generic record-form machinery, even when architecturally synthetic (`DForm_2`); downstream consumers must respect that nuance.
- `MemriOp`, `XFormMemOp`, `Prefixed`, and extension flags affect backend behavior indirectly through `TSFlags`, so silent drift from consumers is dangerous.
- Composite/pseudo classes can obscure whether an instruction is real, emit-time only, or post-RA expanded.

Study notes:
- Start with `I` and `I2`, then trace one representative family each: `DForm_*`, `XForm_base_r3xo`, `XX3Form`, `XLForm_2`, `XOForm_1`.
- Watch naming conventions: suffixes usually indicate operand omissions/fixed fields (`_memOp`, `_ext`, `_zero`, `_swapped`, `_Rc`).
- This file is the encoding vocabulary for the whole PPC backend; reading later instruction-definition files is much easier once these templates are mapped.
