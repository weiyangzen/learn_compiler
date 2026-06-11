# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVBuiltins.td

Source group: `group-006580-9a4748bfdfb6`
Grouped report: `Docs/researches/groups/group-006580-9a4748bfdfb6_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVBuiltins.td`
- Purpose: declarative TableGen source for SPIR-V builtin lowering. It classifies demangled builtin names, maps them either to native SPIR-V opcodes, external instruction-set numbers, query metadata, or builtin type records, and generates lookup tables/search indices.
- Important symbols/configuration:
  - `InstructionSet`, `BuiltinGroup`, `DemangledBuiltin`, `DemangledBuiltins`, `lookupBuiltin` are the top-level taxonomy and primary name/set lookup.
  - `ExtendedBuiltin` / `NativeBuiltin` split lowering into `OpExtInst` vs direct SPIR-V instruction emission.
  - Multi-classes such as `DemangledExtendedBuiltin`, `DemangledNativeBuiltin`, `DemangledGroupBuiltin`, `DemangledConvertBuiltin`, `DemangledVectorLoadStoreBuiltin` generate large builtin families from naming patterns.
  - Derived properties are string-driven: `GroupBuiltin.GroupOperation`, `ConvertBuiltin.{IsSaturated,IsRounded,IsBfloat16,IsTF32,RoundingMode}`, `VectorLoadStoreBuiltin.ElementCount`, `IntegerDotProductBuiltin.IsSwapReq`.
  - Also defines builtin type/name bridges: `BuiltinType`, `OpenCLType`, plus OpenCL enums like `CLMemoryScope`, sampler flags, memory fences.
- Dependencies: relies on upstream TableGen support types not shown here (`GenericEnum`, `GenericTable`, `SearchIndex`, `Op`, `BuiltIn`, `FPRoundingMode`). C++ lowering code can then consume generated tables via names like `lookupNativeBuiltin`, `lookupExtendedBuiltin`, etc.
- Integration role: this is effectively the SPIR-V backend’s builtin ABI database. `SPIRVCallLowering` and other lowering/emission code can demangle a call, consult generated tables, and choose the correct lowering path.
- Risks:
  - Many semantics are inferred from substrings in builtin names; renames or spelling inconsistencies silently change behavior.
  - `minNumArgs/maxNumArgs` are part of lowering contracts; mismatches against frontend IR shapes will surface late.
  - Massive generated families make duplicate/overlapping names easy to introduce.
- Study notes: read it in layers: instruction sets/groups, demangled builtin registry, extinst/native/group/query/convert/vector-load-store/type sections. The multiclasses are the real compression mechanism.
