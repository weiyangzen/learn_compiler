# Research: sources/llvm-project/llvm/utils/TableGen/Basic/IntrinsicEmitter.cpp

Source group: `group-007274-58ff72d48b92`
Grouped report: `Docs/researches/groups/group-007274-58ff72d48b92_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Basic/IntrinsicEmitter.cpp`
- Purpose: `gen-intrinsic-enums` and `gen-intrinsic-impl` backend generating intrinsic enums, type-signature encodings, name/target tables, attribute builders, pretty-printer hooks, and builtin-to-intrinsic maps.
- Important symbols: `IntrinsicEmitter::EmitEnumInfo`, `EmitIITInfo`, `EmitTargetInfo`, `EmitIntrinsicToNameTable`, `EmitGenerator`, `EmitAttributes`, `EmitPrettyPrintArguments`, `EmitIntrinsicToBuiltinMap`, plus `ComputeTypeSignature` and `encodePacked`.
- Dependencies/integration/risk/study notes: built on `CodeGenIntrinsicTable`, `SequenceToOffsetTable`, `StringToOffsetTable`, `MemoryEffects`, and command-line option `-intrinsic-prefix`; uses compact fixed or long IIT encodings, deduplicated attribute sets, and sorted builtin lookup tables; risks include packing-width limits, exact ordering requirements for enum IDs and binary search, and correctness of builtin common-prefix stripping.
