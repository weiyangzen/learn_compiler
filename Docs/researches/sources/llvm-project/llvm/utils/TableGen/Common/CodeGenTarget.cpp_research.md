# Research: sources/llvm-project/llvm/utils/TableGen/Common/CodeGenTarget.cpp

Source group: `group-007278-38b98c6bc392`
Grouped report: `Docs/researches/groups/group-007278-38b98c6bc392_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenTarget.cpp`
Purpose: wraps the target-level TableGen record set and exposes validated, cached views of instructions, registers, scheduling models, parsers/writers, and value types.

Important symbols/configuration:
- `getValueType` and `getEnumName` map between TableGen value-type records and `MVT`.
- `CodeGenTarget::CodeGenTarget` enforces a single `Target` definition and caches `Fusion` records.
- `getAsmParser`, `getAsmWriter`, and parser/writer variant helpers are controlled by `cl::opt` selectors `asmparsernum` and `asmwriternum`.
- `getRegBank`, `getRegisterByName`, `getRegisterClass`, `getRegisterVTs`, `ReadLegalValueTypes` expose register-bank and legal-type data lazily.
- `getSchedModels()` lazily constructs `CodeGenSchedModels`.
- `ReadInstructions` and `ComputeInstrsByEnum` populate instruction wrappers, assign enum values, count pseudos, and define ordering slices used elsewhere.
- `reverseBitsForLittleEndianEncoding` mutates `InstructionEncoding` records to reverse bit order for little-endian encoded targets.

Dependencies:
- Depends on `CodeGenInstruction`, `CodeGenRegisters`, `CodeGenSchedule`, `CodeGenHwModes`, `RecordKeeper`, command-line support, and generated `GenVT.inc`/`TargetOpcodes.def`.
- `ComputeInstrsByEnum` relies on fixed/generic opcodes existing in the record set and on instruction namespace and pseudo flags.

Integration role:
- Central access layer for nearly every common TableGen backend.
- Its instruction ordering APIs directly support `CodeGenSchedule.cpp`’s regex/prefix logic and enum emission.

Risks:
- `reverseBitsForLittleEndianEncoding` mutates TableGen records in place; the file comments already mark this as a workaround.
- Many getters fatal on bad indexes or missing definitions; command-line selection errors surface at generation time.
- `GetInstByName` calls `Records.getDef(Name)` before checking `Rec`, so callers rely on the record existing.

Study notes:
- The instruction ordering contract matters: fixed generic opcodes first, then target pseudos, then non-pseudos, both lexicographically sorted within their buckets.
- Lazy initialization dominates the class design; the `.h` makes more sense after reading this implementation.
