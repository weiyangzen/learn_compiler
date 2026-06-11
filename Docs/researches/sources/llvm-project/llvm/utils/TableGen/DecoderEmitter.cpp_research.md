# Research: sources/llvm-project/llvm/utils/TableGen/DecoderEmitter.cpp

Source group: `group-007281-aceabbfa3d1b`
Grouped report: `Docs/researches/groups/group-007281-aceabbfa3d1b_research.md`

## `sources/llvm-project/llvm/utils/TableGen/DecoderEmitter.cpp`
- Purpose: main fixed/variable-length disassembler decoder generator. It parses `InstructionEncoding` records, builds a decision tree over mandatory encoding bits, emits per-pattern operand decoding code, and serializes decoder tables plus the runtime interpreter.
- User-facing configuration flags:
  - `-suppress-per-hwmode-duplicates` controls duplication vs factoring of encodings across hardware modes.
  - `-use-fn-table-in-decode-to-mcinst` swaps a giant switch for a function-pointer table.
  - `-specialize-decoders-per-bitwidth` emits bitwidth-specialized `decodeToMCInst`.
  - `-ignore-non-decodable-operands` and `-ignore-fully-defined-operands` weaken strictness of operand decoding generation.
- Core classes/algorithms:
  - `DecoderEmitter` owns parsed `InstructionEncoding`s and partitions them by HwMode.
  - `Filter` groups candidate encodings by a selected bit range into constant-value buckets vs variable encodings.
  - `FilterChooser` recursively chooses “best” bit ranges to discriminate encodings, tracking already-filtered bits with `KnownBits`; unresolved ambiguity triggers conflict dumps.
  - `DecoderTreeBuilder` converts `FilterChooser` results into `DecoderTreeNode` graphs.
- Operand decoder generation:
  - `emitBinaryParser` synthesizes extraction/assembly of operand values from bitfields, constants, or target decoder methods.
  - `getDecoderString` builds reusable decoder snippets per encoding.
  - `getPredicateString` lowers TableGen predicates into runtime checks.
- Runtime interpreter emission:
  - `emitDecoderFunction` emits `decodeToMCInst`, either as switch or table of helpers.
  - `emitDecodeInstruction` emits the bytecode interpreter over opcodes like `OPC_Scope`, `OPC_SwitchField`, `OPC_CheckField`, `OPC_CheckPredicate`, `OPC_Decode`, `OPC_SoftFail`.
  - Variable-length targets also get `InstrLenTable`; some decoder-table bitwidth checks are guarded by `SpecializeDecodersPerBitwidth`.
- Integration/dependencies:
  - Heavy use of `InstructionEncoding`, `VarLenInst`, `CodeGenHwModes`, `DecoderTree`, `DecoderTableEmitter`, `SubtargetFeatureInfo`, and MC-layer concepts.
  - `EmitDecoder` is the externally called backend hook used by `DisassemblerEmitter.cpp`.
- Risks:
  - Conflict handling is fatal after dumping ambiguous encodings; targets must supply enough encoding entropy/predicates.
  - `SoftFail` masks and field extraction assume pieces fit in `uint64_t` in several paths, despite comments noting large-`InsnType` limitations.
  - Duplicate suppression across HwModes changes table factoring behavior and could hide/expose target modeling issues.
- Study notes: read this in three passes: encoding collection, filter/tree construction, then emitted interpreter/runtime.
