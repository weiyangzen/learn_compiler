# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVBuiltins.h

Source group: `group-006579-e2634fb72431`
Grouped report: `Docs/researches/groups/group-006579-e2634fb72431_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVBuiltins.h`
Purpose: public interface for the builtin-lowering and builtin-type-lowering services implemented in `SPIRVBuiltins.cpp`.

Important symbols/configuration:
- `lookupBuiltinNameHelper(...)`: exposed name-normalization helper, optionally returning `FPDecorationId`.
- `lowerBuiltin(...)`: main builtin call lowering API; returns `std::optional<bool>` so callers can distinguish “not a recognized builtin” from “recognized but lowering failed”.
- `mapBuiltinToOpcode(...)`: lightweight query interface for builtin classification/opcode/extinst lookup.
- Parsing helpers:
  - `parseBuiltinCallArgumentBaseType(...)`
  - `parseBuiltinTypeStr(...)`
  - `parseBuiltinCallArgumentType(...)`
  - `parseBuiltinTypeNameToTargetExtType(...)`
- `lowerBuiltinType(...)`: lowers builtin/opaque types to SPIR-V type instructions using `SPIRVGlobalRegistry`.

Dependencies:
- Declares APIs in terms of `SPIRVGlobalRegistry`, `MachineIRBuilder`, `CallBase`, LLVM `Type`, `TargetExtType`, and SPIR-V enums such as `InstructionSet` and `AccessQualifier`.
- This header is thin; implementation detail lives entirely in the `.cpp` and generated table helpers.

Integration role:
- Provides the SPIR-V backend’s callable surface for builtin recognition/lowering from other lowering passes/components.
- Also provides parsing utilities so other code can inspect demangled builtin signatures without duplicating the string parsing logic.

Risks:
- API shape exposes demangled-string dependence directly; callers must provide the exact expected builtin skeleton.
- `lowerBuiltin(...)` requires consistent register/type state (`OrigRet`, `OrigRetTy`, `Args`, registry contents), so misuse at call sites can trigger hard assertions in the implementation.

Study notes:
- The header cleanly separates three concerns: builtin call lowering, builtin type lowering, and demangled signature parsing.
- For behavior, this file is mostly a roadmap into the implementation rather than a source of logic by itself.
