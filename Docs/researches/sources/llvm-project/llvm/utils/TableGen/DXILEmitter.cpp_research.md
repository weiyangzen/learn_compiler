# Research: sources/llvm-project/llvm/utils/TableGen/DXILEmitter.cpp

Source group: `group-007281-aceabbfa3d1b`
Grouped report: `Docs/researches/groups/group-007281-aceabbfa3d1b_research.md`

## `sources/llvm-project/llvm/utils/TableGen/DXILEmitter.cpp`
- Purpose: emits DXIL operation metadata tables/macros from `DXIL.td`-style records: opcodes, classes, parameter types, attributes, overload masks, stage masks, intrinsic mappings, and operation lookup helpers.
- Central data structure: `DXILOperationDesc` normalizes one `DXILOp` record into opcode/name/class/doc, operand type records, overload/stage/attribute versioned records, intrinsic mappings, and `OverloadParamIndex`.
- Important helpers:
  - `ascendingSortByVersion` sorts versioned record lists by `dxil_version`.
  - `GetIntrinsicName` extracts the LLVM intrinsic name from `int_*` defs.
  - `getOverloadKindStr`, `getOverloadMaskString`, and `getStageMaskString` encode versioned capabilities into emitted enum-mask expressions.
  - `stripIntrinArgSelectTypePrefix` validates `IntrinArgSelectType` naming.
- Emission coverage:
  - Macro lists: `DXIL_VERSION`, `DXIL_OPCODE`, `DXIL_OPCLASS`, `DXIL_OP_PARAM_TYPE`, `DXIL_ATTRIBUTE`, `DXIL_OP_ATTRIBUTES`, `DXIL_OP_FUNCTION_TYPE`, `DXIL_OP_INTRINSIC`, `DXIL_OP_INTRINSIC_ARG_SELECT_TYPE`.
  - Operation table mode (`DXIL_OP_OPERATION_TABLE`) emits `ShaderKind`, `getOpCodeProperty`, `getOpCodeName`, and `getOpCodeClassName`.
  - `SequenceToOffsetTable` compacts opcode/class strings.
- Integration role: backend entry is `gen-dxil-operation`; consumers can include generated output multiple ways by defining the macro hooks they want.
- Dependencies: TableGen records, `DXILABI.h`, `VersionTuple`, `StringSwitch`, `SequenceToOffsetTable`.
- Risks:
  - Several validation failures are fatal (`UnknownOpClass`, missing stages, duplicate opcodes, bad intrinsic arg select naming).
  - `getOverloadKindStr` is explicitly called out as a hack and only handles enumerated known type names.
  - `getOpCodeProperty` uses `lower_bound` over a sorted array rather than direct indexing; the FIXME notes incompleteness of opcode coverage assumptions.
- Study notes: the file is mostly record normalization plus multiple “emit same source of truth in different macro/table shapes” passes.
