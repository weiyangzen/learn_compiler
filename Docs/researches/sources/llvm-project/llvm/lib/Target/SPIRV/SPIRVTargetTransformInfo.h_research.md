# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTargetTransformInfo.h

Source group: `group-006585-93e6c6d16243`
Grouped report: `Docs/researches/groups/group-006585-93e6c6d16243_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTargetTransformInfo.h`
Purpose: declaration of the SPIR-V TTI implementation layered on `BasicTTIImplBase`.

Important symbols/configuration: `getPopcntSupport()` declares popcount fast for power-of-two integer widths up to 64 bits and software-only otherwise; `getFlatAddressSpace()` returns `0` for shader mode and `4` otherwise, matching the comment about differing Clang SPIR address-space maps. It also disables vector element indexing via GEP, exposes masked gather/scatter legality hooks, and marks partial reduction cost as invalid to discourage that transform.

Dependencies/integration role: this is the target-facing contract LLVM optimizers query before IR and late codegen transforms. It depends on `SPIRVSubtarget` and target lowering state to answer legality questions.

Risks/study notes: the header documents several semantic mismatches between generic LLVM assumptions and SPIR-V reality, especially around address spaces and legal vector/pointer behavior. If an optimization looks surprising, these overrides are the first policy layer to inspect.
