# Research: sources/llvm-project/llvm/lib/Transforms/Utils/ValueMapper.cpp

Source group: `group-006697-06dfe08f4139`
Grouped report: `Docs/researches/groups/group-006697-06dfe08f4139_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/ValueMapper.cpp`
Purpose: core implementation of LLVM value/metadata remapping used by cloning, linking, importing, and other IR transformation utilities.

Important symbols/configuration:
- `Mapper` is the main engine behind the public `ValueMapper` wrapper.
- `MappingContext` supports alternate `ValueToValueMapTy` plus optional `ValueMaterializer`; scheduled work items carry an `MCID`.
- Worklist machinery (`WorklistEntry`, `flush`) defers remapping of:
  - global initializers,
  - appending globals,
  - aliases/ifuncs,
  - whole functions.
- `mapValue` handles:
  - seeded mappings,
  - materialization,
  - identity mapping for globals,
  - inline asm with optional type remap,
  - `MetadataAsValue` / `LocalAsMetadata` / `DIArgList`,
  - special constants like `BlockAddress`, `DSOLocalEquivalent`, `NoCFIValue`,
  - recursively rebuilt constants with optional type remapping.
- `DelayedBasicBlock` supports `BlockAddress` mapping before function bodies are materialized.
- Metadata remapping is split between `Mapper` and `MDNodeMapper`.
  - Distinct nodes may be reused or cloned depending on flags.
  - Uniqued nodes are remapped through a post-order graph algorithm with change propagation and cycle resolution.
- `remapInstruction`, `remapFunction`, `remapDbgRecord`, `remapGlobalObjectMetadata` update operands, PHIs, metadata, debug records, function types, typed attributes, and source atoms.
- Public `ValueMapper` methods are mostly thin wrappers around a `FlushingMapper` RAII helper.

Dependencies:
- Broad IR surface area: values, constants, metadata/debug metadata, instructions, globals, aliases, ifuncs.
- Remap flags and helper interfaces from `ValueMapper.h`.
- `TrackingMDRef`, `TempMDNode`, `MDNode::replaceWithUniqued/distinct`.

Integration role:
- Shared low-level remapping substrate for many TransformUtils facilities, especially cloning and IR motion across modules/functions.

Risks:
- Semantics depend strongly on `RemapFlags`; e.g. missing locals, module-level identity mapping, metadata reuse.
- Metadata mapping is subtle because uniqued/distinct nodes and cycles are handled differently.
- Deferred work must be flushed; destructor asserts no pending work.
- `ConstantAsMetadata` is intentionally not memoized due to lifetime issues.

Study notes:
- Read in layers: public `ValueMapper` API, then `Mapper::mapValue`, then metadata-specific `MDNodeMapper`.
- `flush()` is critical; many mappings are intentionally incomplete until deferred global/function work runs.
- The file mixes value remapping, metadata graph rewriting, and debug-info repair; treat them as separate subsystems.
