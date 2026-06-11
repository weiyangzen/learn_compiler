# Research: sources/llvm-project/llvm/lib/Target/RISCV/AsmParser/RISCVAsmParser.cpp

Source group: `group-006559-b66424a27b05`
Grouped report: `Docs/researches/groups/group-006559-b66424a27b05_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/AsmParser/RISCVAsmParser.cpp`
- Purpose: target MC asm parser for RISC-V. It turns textual assembly into `MCInst`, enforces operand/feature constraints, handles target directives, and expands many pseudos before streaming.
- Core types:
  - `RISCVAsmParser : MCTargetAsmParser` owns parsing state, feature toggling, directive handling, instruction matching, validation, and pseudo expansion.
  - `RISCVOperand : MCParsedAsmOperand` is the operand sum type. It carries tokens, registers, expressions, FP immediates, CSR names/encodings, vector `vtype`, fence args, reg lists, stack adjustments, and custom `reg(reg)` operands.
  - `ParserOptionsSet` currently tracks PIC mode, independent of feature bits.
- Important configuration/state:
  - `FeatureBitStack` + `ParserOptionsStack` implement `.option push`/`.option pop`; code asserts the stacks stay synchronized.
  - `AddBuildAttributes` can force emission of target attributes at parser construction.
  - Constructor checks ABI/feature mismatches (`f`/`d` ABI without `F`/`D`) and seeds `ParserOptions.IsPicEnabled` from `MCObjectFileInfo`.
  - TableGen-generated matcher/diagnostic code is central: `RISCVGenAsmMatcher.inc`.
- Parsing surface:
  - Register parsing normalizes ABI/default names and rejects `x16-x31` under RVE.
  - Custom operand parsers cover CSR/system registers, relocations/specifiers, `call`/jump symbols, vector `vtype`, mask/vscale pseudo-register syntax, GPR-as-FPR/Zfinx cases, fence rounding modes, zero-offset mem operands, reg lists for Zc push/pop, and `.insn` opcode operands.
  - `parseDirective` handles `.option`, `.attribute`, `.insn`, `.variant_cc`.
  - `resetToArch` and `.option arch`/`.attribute arch` mutate live feature bits by parsing arch strings, with explicit RV32/RV64 switch restrictions for `.option arch`.
- Matching and diagnostics:
  - `matchAndEmitInstruction` delegates to generated matcher, then maps many target-specific match failures into precise user errors, especially immediate range messages and specifier requirements.
  - `validateTargetOperandClass` coerces ambiguous parsed registers into narrower classes (`FPR32/16/128/256`, `VRM2/4/8`, GPR-as-FPR cases).
  - `validateInstruction` performs semantic checks that TableGen classes cannot express well: vector register group overlap, v0 mask hazards, special pseudo temp restrictions, load-pair overlap rules, Qualcomm/SiFive/T-Head style constraints.
- Pseudo/integration role:
  - `processInstruction` is the main post-match lowering hook. It expands `li`, `la`/TLS forms, symbol-based loads/stores, sign/zero-extend pseudos, vector compare pseudos, and some canonicalization cases like `PACK{,W} ... , x0`.
  - `emitToStreamer` optionally compresses with `RISCVRVC::compress` unless exact assembly is enabled; it increments `RISCVNumInstrsCompressed`.
  - Pseudo address materialization relies on `emitAuipcInstPair` and relocation-bearing `MCSpecifierExpr`.
- Dependencies:
  - Heavy MC layer usage (`MCExpr`, `MCInst`, `MCStreamer`, `MCSubtargetInfo`, `MCAsmParser`).
  - RISC-V target metadata/helpers from `MCTargetDesc`, `RISCVISAInfo`, `RISCVBaseInfo`, `RISCVMatInt`, `RISCVTargetStreamer`, register classes, relocation specifiers, and attribute helpers.
- Risks:
  - Very stateful parser; feature mutation during parsing means directive ordering matters.
  - Immediate validation mixes symbolic and constant forms; RV32 sign-fixups via `fixImmediateForRV32` are subtle and easy to regress.
  - Vector operand validation depends on named operand indices and TSFlags; opcode/table changes can silently desync checks.
  - `.option arch` incremental enable/disable logic has bespoke dependency checks and explicitly notes incomplete version-number support.
- Study notes:
  - Read in flow order: constructor/state helpers -> operand predicates/builders -> `matchAndEmitInstruction` -> directive parsing -> pseudo emitters -> `validateInstruction` -> `processInstruction`.
  - The file is effectively the semantic front end for target assembly, while TableGen provides the structural matcher.
