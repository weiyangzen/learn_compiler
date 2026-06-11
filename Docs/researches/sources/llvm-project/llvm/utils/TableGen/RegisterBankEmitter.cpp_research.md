# Research: sources/llvm-project/llvm/utils/TableGen/RegisterBankEmitter.cpp

Source group: `group-007283-8c4f98be7ae5`
Grouped report: `Docs/researches/groups/group-007283-8c4f98be7ae5_research.md`

## `sources/llvm-project/llvm/utils/TableGen/RegisterBankEmitter.cpp`
- Purpose: `-gen-register-bank` backend that emits register-bank IDs, coverage masks, size tables, and `RegisterBankInfo` glue for GlobalISel.
- Important symbols/configuration: local `RegisterBank` wrapper, `visitRegisterBankClasses()` traversal, `emitHeader()`, `emitBaseClassDefinition()`, `emitBaseClassImplementation()`.
- Dependencies: `CodeGenRegisters`, `CodeGenTarget`, `InfoByHwMode`, `BitVector`, `MathExtras`, TGTimer.
- Integration role: emits `GET_REGBANK_DECLARATIONS`, `GET_TARGET_REGBANK_CLASS`, and `GET_TARGET_REGBANK_IMPL` fragments for `<Target>GenRegisterBankInfo`.
- Risks: ambiguous or missing regclass-to-bank mappings are encoded as `InvalidRegBankID`; bank/class name collisions only warn even though they can make MIR ambiguous; bank “size” is derived from the largest spill size in the bank, not a true register-width model.
- Study notes: membership expansion includes explicit classes, subclasses, and compatible subreg-classes; coverage arrays are bitsets over register-class enum values; the constructor asserts emitted bank indices match their declared IDs.
