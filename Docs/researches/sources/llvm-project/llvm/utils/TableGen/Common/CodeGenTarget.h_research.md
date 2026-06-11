# Research: sources/llvm-project/llvm/utils/TableGen/Common/CodeGenTarget.h

Source group: `group-007278-38b98c6bc392`
Grouped report: `Docs/researches/groups/group-007278-38b98c6bc392_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenTarget.h`
Purpose: declares the main target wrapper API used by LLVM TableGen backends and the `ComplexPattern` helper for SelectionDAG pattern metadata.

Important symbols/configuration:
- `CodeGenTarget` stores the `Target` record, instruction map/cache, register bank, legal value types, `CodeGenHwModes`, macro fusions, and lazily built `CodeGenSchedModels`.
- Accessors expose target-wide configuration such as register renaming, interval registers, asm parser/writer choice, little-endian encoding, variable-length encodings, and instruction property guessing.
- Instruction APIs define stable enum-order slices: `getGenericInstructions`, `getTargetPseudoInstructions`, and `getTargetNonPseudoInstructions`.
- Register helpers normalize direct `RegisterClass`, `RegisterOperand`, and `RegClassByHwMode` references.
- `ComplexPattern` stores SelectionDAG matcher metadata: value type, arity, selector name, root nodes, SDNP property bits, synthetic complexity, and `WantsRoot`/`WantsParent`.

Dependencies:
- Includes `CodeGenInstruction.h`, hardware-mode support, codegen intrinsic support, and machine value type definitions.
- Forward-declares scheduling and register-bank components to keep the public header lighter.

Integration role:
- Primary shared abstraction layer for common TableGen code.
- Provides the target/instruction/register context consumed by scheduling, GlobalISel match table generation, and other backends.

Risks:
- Many APIs are cache-backed and rely on ordered initialization inside private helpers.
- `getInitValueAsRegClass(..., AssumeRegClassByHwModeIsDefault=true)` is explicitly documented as a hack; callers inherit that ambiguity.

Study notes:
- The comment on `getInstructions()` is the strongest source of truth for instruction ordering guarantees.
- `ComplexPattern` is intentionally lightweight here; its real behavior is mostly in consumers.
