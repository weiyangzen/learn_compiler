# Research: sources/llvm-project/llvm/utils/TableGen/Basic/VTEmitter.cpp

Source group: `group-007275-3adde85a161a`
Grouped report: `Docs/researches/groups/group-007275-3adde85a161a_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Basic/VTEmitter.cpp`
- Purpose: TableGen backend `gen-vt` that emits value-type metadata fragments from `ValueType` records, including per-type attributes, contiguous enum ranges, vector attributes, and LLVM IR type construction helpers.
- Important symbols: `VTEmitter::run`, helper `vTtoGetLlvmTyString`, local `VTRange`, and `UpdateVTRange`. Output is gated by preprocessor selectors `GET_VT_ATTR`, `GET_VT_RANGES`, `GET_VT_VECATTR`, and `GET_VT_EVT`.
- Configuration/logic: Records are sorted by `LessRecordByID()` so emitted value types preserve declaration order; this is required so computed `VTRanges` remain contiguous. `VTsByNumber` is hard-sized to 512 and guarded by `assert(Number < ... )`, implying generated `ValueType` IDs must fit `uint16_t` and current table size assumptions.
- Dependencies: Uses `RecordKeeper`/`Record` APIs heavily for flags like `isVector`, `isScalable`, `isRISCVVecTuple`, `isNormalValueType`, `isCheriCapability`, and fields like `ElementType`, `LLVMName`, `Size`, `NF`, `nElem`.
- Integration role: Feeds foundational type information into other TableGen-generated code and build steps; `Common/CMakeLists.txt` explicitly depends on `vt_gen`, matching this file’s role as a bootstrap/basic emitter.
- Risks: Several `llvm_unreachable("Unhandled case")` paths mean unexpected type categories or unsupported FP sizes will hard-fail generation. Range tracking asserts on gaps, so adding new `ValueType` records out of expected grouped order can break generation.
- Study notes: The integer/FP “kind strength” values in `GET_VT_ATTR` use `Name[0] == 'i'/'f' ? 3 : 1`, so emitted metadata distinguishes canonical integer/float naming from other integer/FP-like types. RISC-V vector tuples are treated specially and mapped to `TargetExtType`.
