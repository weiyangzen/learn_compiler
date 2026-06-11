# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizeZeroSizeArrays.cpp

Source group: `group-006583-bd22d8068d02`
Grouped report: `Docs/researches/groups/group-006583-bd22d8068d02_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizeZeroSizeArrays.cpp`
- Purpose: module pass that rewrites unsupported zero-sized arrays (`[0 x T]`) for SPIR-V environments where they are illegal.
- Important symbols: recursive predicates `hasZeroSizeArray` / `shouldLegalizeInstType`; `SPIRVLegalizeZeroSizeArraysImpl`; `legalizeType` (arrays become generic pointers; structs rebuilt recursively); `legalizeConstant`; visitor methods for `Alloca`, `Load`, `Store`, `Select`, `ExtractValue`, `InsertValue`; `TypeMap`, `GlobalMap`, `ToErase`.
- Dependencies/integration: depends on `SPIRVTargetMachine` and `storageClassToAddressSpace`; skips work for shader mode and AMD vendor triple; creates replacement globals before RAUW/erase to keep initializers and references legal.
- Behavior notes: zero-byte `alloca` becomes `alloca i8`; loads/selects/extracts of legalized array types are replaced with poison; stores are dropped; insertvalue collapses to the aggregate operand; globals with zero-sized arrays are recreated with legalized types and bitcasted back to old pointer types for use replacement.
- Risks/study notes: several TODOs explicitly leave GEP/PHI and struct-containing-zero-array instruction cases incomplete; array legalization is blunt (`[N x T]` to generic pointer for any array type that reaches `legalizeType`), so understanding caller reachability matters; appending globals get linkage rewritten to `ExternalWeakLinkage`.
