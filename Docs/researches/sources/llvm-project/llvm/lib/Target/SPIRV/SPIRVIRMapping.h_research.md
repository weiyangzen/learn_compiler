# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVIRMapping.h

Source group: `group-006582-13cb0b060a31`
Grouped report: `Docs/researches/groups/group-006582-13cb0b060a31_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVIRMapping.h`
- Purpose: generic deduplication/mapping layer for SPIR-V entities that must be unique in module layout, keyed by LLVM IR object/type or existing machine instruction and scoped by `MachineFunction`.
- Important symbols:
  - `SPIRV::to_hash(const MachineInstr*)`: hashes opcode plus non-def operand shape/immediates to detect stale records.
  - `MIHandle`, `IRHandle`, `IRHandleMF`: compact identity tuples for stored defs and lookup keys.
  - `SpecialTypeKind`: discriminates special handles like images, samplers, pipes, explicit-layout types, Vulkan buffers.
  - `ImageAttrs` and `irhandle_*` helpers: canonicalize special SPIR-V type identity.
  - `SPIRVIRMapping::add/find/findMI/erase`: core bidirectional map management between logical identity and defining machine instruction.
- Dependencies: SPIR-V MC enums, `SPIRVUtils::unifyPtrType`, LLVM `DenseMap`, `MachineIRBuilder`, `MachineModuleInfo`.
- Integration role: `SPIRVGlobalRegistry` inherits this to reuse duplicate suppression for `OpType*`, constants, and other globally-placed SPIR-V instructions.
- Risks:
  - Staleness detection is heuristic: hash excludes register operand identities beyond type/immediate shape, so semantic mutations without structural change may not invalidate.
  - Mapping is per `MachineFunction`; cross-function uniqueness is modeled via explicit function scoping, so callers must pass the right MF.
  - `type_has_layout_decoration` only treats structs/arrays specially; any future layout-sensitive type kind must be added.
- Study notes: understand `IRHandle` construction first; most “why did this type get reused/not reused?” questions flow from these handle builders.
