# Research: sources/llvm-project/llvm/test/TableGen/DecoderEmitter/DecoderEmitterFnTable.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/DecoderEmitterFnTable.td`
Purpose: checks `-use-fn-table-in-decode-to-mcinst` for a fixed-width decoder. `Inst0..3` create four decode cases, and `CHECK`s require separate `decodeFn_N` helpers plus a `decodeFnTable[]` dispatch. Role: guards an alternative control-flow shape for disassembler codegen. Study note: useful when inspecting code-size vs switch-based decode changes.
