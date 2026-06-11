# Research: sources/llvm-project/llvm/lib/Target/Mips/AsmParser/MipsAsmParser.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/Mips/AsmParser/MipsAsmParser.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/Mips/AsmParser/MipsAsmParser.cpp/chunk-1e6deab9aca2-00001-of-00002_research.md` |
| 2 | 262144-306478 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/Mips/AsmParser/MipsAsmParser.cpp/chunk-1e6deab9aca2-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-1e6deab9aca2-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/Mips/AsmParser/MipsAsmParser.cpp`

Partial file implementing LLVM’s MIPS target assembly parser. This chunk covers parser state, operand modeling, instruction matching/diagnostics, many pseudo-instruction expansions, register parsing, relocation-expression parsing, memory operand parsing, and many `.set` directive handlers.

**Purpose**

- Converts MIPS assembly syntax into `MCInst` objects and emits them through `MCStreamer` / `MipsTargetStreamer`.
- Handles MIPS-specific assembler behavior: ABI selection, feature toggles, macro expansion, delay slots, forbidden slots, PIC address materialization, relocation modifiers, register aliases, and directive state.
- Uses generated matcher data from `MipsGenAsmMatcher.inc`.

**Important Symbols And Configuration**

- `MipsAssemblerOptions`: mutable assembler state for `.set` directives:
  - `$at` register index.
  - reorder/noreorder.
  - macro/nomacro.
  - active `FeatureBitset`.
  - `AllArchRelatedMask` used by `selectArch()` to clear architecture-related features before toggling a new arch.
- `MipsAsmParser`: main target parser subclass of `MCTargetAsmParser`.
  - Tracks `ABI`, `AssemblerOptions`, current function, endianness, PIC state, `.cprestore`, `$gp`, forbidden-slot state, and register aliases from `.set`.
  - Feature helpers: `hasMips32r6()`, `inMicroMipsMode()`, `isGP64bit()`, `useOddSPReg()`, `useSoftFloat()`, etc.
  - Directive parsers include `.set at/noat`, `.set reorder/noreorder`, `.set macro/nomacro`, `.set msa/nomsa`, `.set mips16/nomips16`, `.set fp`, `.set oddspreg/nooddspreg`, `.set push/pop`, `.set softfloat/hardfloat`, and several feature-disabling directives.
- `MipsOperand`: parsed operand representation.
  - Kinds: immediate, memory, register index, token, register list.
  - Register classes are represented as broad `RegKind` bitmasks, then coerced during rendering.
  - Provides many matcher predicates such as `isGPRAsmReg()`, `isMemWithSimmOffset()`, `isScaledUImm()`, `isRegList16()`, and add/render methods like `addGPR32AsmRegOperands()` and `addMemOperands()`.

**Dependencies**

- LLVM MC layer: `MCAsmParser`, `MCStreamer`, `MCInst`, `MCExpr`, `MCSymbol`, `MCSubtargetInfo`, `MCInstrInfo`, `MCRegisterInfo`.
- MIPS target descriptions: ABI info, base info, streamer, register classes, opcode enums, relocation specifiers.
- ELF-specific logic appears in PIC symbol classification and `.rodata` emission.
- External command-line options:
  - `EmitJalrReloc`
  - `NoZeroDivCheck`
- Generated matcher code:
  - `GET_ASSEMBLER_HEADER`
  - `GET_OPERAND_DIAGNOSTIC_TYPES`

**Integration Role**

- `parseInstruction()` tokenizes the mnemonic and operands, then `matchAndEmitInstruction()` calls the generated matcher.
- `processInstruction()` is the central post-match path:
  - Validates branch ranges/alignment.
  - Warns on deprecated `ssnop` and division by zero.
  - Converts PIC `j` to `beq $zero,$zero`.
  - Expands PIC `jal symbol` into address load plus `jalr`, optionally emitting `R_MIPS_JALR` / `R_MICROMIPS_JALR`.
  - Expands memory instructions whose offsets cannot fit.
  - Handles microMIPS immediate restrictions and GP-relative load optimization.
  - Manages delay slots, forbidden slots, `.set noreorder/reorder`, and `.cprestore` restore emission.
- `tryExpandInstruction()` dispatches many pseudo opcodes to expansion helpers: load immediates, address loads, branch macros, div/rem macros, unaligned loads/stores, comparison aliases, rotations, multiply overflow macros, doubleword load/store macros, MT aliases, etc.
- Relocation parsing supports operators such as `%hi`, `%lo`, `%got`, `%got_disp`, `%call16`, `%pcrel_hi`, TLS-related forms, and nested prefix operators.

**Risks And Edge Cases**

- Macro expansion frequently requires `$at`; `.set noat` causes parse errors for many pseudo-instructions.
- PIC address expansion is ABI-sensitive and has explicit unsupported cases, including large N32/N64 offsets and some XGOT/microMIPS FIXME paths.
- Delay slot and forbidden-slot handling mutates emitted directive state; regressions here can change instruction scheduling semantics.
- Memory offset expansion is split between 16-bit and 9-bit forms and depends on load/store kind, destination register class, base/destination aliasing, ABI pointer width, and relocation form.
- Several expansions depend on endianness, especially unaligned loads/stores and doubleword/FPU constant handling.
- Some parser behavior intentionally matches GAS compatibility, including special cases for pseudo-branches involving `$zero`.
- The chunk ends mid-`parseSetAssignment()`, so later directive handling and file registration are not visible here.

**Study Notes**

- Start with `processInstruction()` to understand the full parse-match-expand-emit pipeline.
- Then read `MipsOperand` because matcher predicates and render methods explain how textual operands become concrete register classes/immediates.
- For ABI/binary-tooling behavior, focus on `loadAndAddSymbolAddress()`, `parseRelocExpr()`, memory expansion helpers, and PIC `jal` handling.
- For assembler-state behavior, focus on `MipsAssemblerOptions`, `.set push/pop`, feature toggling helpers, and `$at` handling.

### Chunk 2: `chunk-1e6deab9aca2-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/Mips/AsmParser/MipsAsmParser.cpp`

This chunk implements much of the MIPS target-specific assembler directive parsing for LLVM MC. It translates parsed directives into target streamer calls, mutates assembler/subtarget feature state, validates ABI/ISA restrictions, and registers the parser for MIPS target variants.

Important symbols and behavior:
- `.set` handling is centralized in `parseDirectiveSet()`, dispatching options such as `arch`, `mips0`, ISA levels, `micromips`, `dsp`, `msa`, `softfloat`, `hardfloat`, `crc`, `virt`, and `ginv`.
- `parseSetArchDirective()` accepts `.set arch=<name>` and maps user spellings like `octeon`, `octeon+`, and `r4000` to feature names before calling `selectArch()`.
- `parseSetFeature()` sets feature bits or selects an architecture, then emits the matching streamer directive.
- PIC/global-pointer directives include `.cpadd`, `.cpload`, `.cplocal`, `.cprestore`, `.cpsetup`, and `.cpreturn`.
- Procedure metadata directives include `.ent`, `.end`, `.frame`, `.mask`, and `.fmask`, maintaining `CurrentFn`, `IsCpRestoreSet`, and frame/save metadata.
- ABI/module directives are handled by `parseDirectiveModule()` and `parseDirectiveModuleFP()`, updating module feature bits and synchronizing ABI flags through `getTargetStreamer().updateABIInfo(*this)`.
- Data relocation directives include `.gpword`, `.gpdword`, `.dtprelword`, `.dtpreldword`, `.tprelword`, and `.tpreldword`.
- Section aliases/directives include `.rdata`, `.sbss`, and `.sdata`, mapped to ELF sections with MIPS-specific flags where needed.
- `LLVMInitializeMipsAsmParser()` registers `MipsAsmParser` for big/little-endian 32/64-bit MIPS targets.
- Generated matcher support is included via `MipsGenAsmMatcher.inc`; `mnemonicIsValid()` checks mnemonic presence in the generated match table.

Key dependencies visible in the chunk:
- LLVM MC parser/streamer types: `MCAsmParser`, `AsmLexer`, `AsmToken`, `MCExpr`, `MCSymbolRefExpr`, `MCSymbol`, `MCSection`.
- MIPS target state and features: `Mips::Feature*`, `MipsABIFlagsSection::FpABIKind`, ABI predicates such as `isABI_O32()`, `isABI_N32()`, `isABI_N64()`.
- Target streamer interface: many `emitDirective*`, `emitFrame`, `emitMask`, `emitFMask`, relocation-value emission helpers, ABI update hooks, and module-directive gating.
- ELF constants: `ELF::SHT_PROGBITS`, `ELF::SHT_NOBITS`, `ELF::SHF_ALLOC`, `ELF::SHF_WRITE`, `ELF::SHF_MIPS_GPREL`.

Integration role:
- This code is the bridge between textual MIPS assembly directives and LLVM MC’s target-specific object/assembly emission.
- Parser-side feature mutation affects later instruction parsing and validation.
- Streamer calls preserve directives for assembly output or encode their effects into ELF metadata, relocations, sections, and ABI flags.
- Generated instruction matcher integration ties directive-controlled feature bits to mnemonic/instruction availability.

Risks and edge cases:
- Return-value conventions are subtle: many parse helpers return `false` after reporting errors because `ParseDirective()` treats recognized directives as handled.
- Some paths consume `EndOfStatement`; others only validate it. This can be fragile when adding new directives.
- PIC state is duplicated: the comment notes `IsPicEnabled` is tracked in both `MipsTargetELFStreamer` and `MipsAsmParser`.
- ABI restrictions are enforced in several places, e.g. `.module nooddspreg` requires O32, `fp=xx` and `fp=32` require O32, and `.cplocal` requires N32/N64.
- ISA-mode conflicts are explicitly guarded for MIPS64R6 with microMIPS.
- `.cprestore` accepts only absolute stack offsets and treats negative offsets as a warning/no-effect case.
- `.module` directives are only allowed before code unless the internal reallow directive resets the streamer gate.

Study notes:
- For directive work, trace both parser state changes and target streamer emission; both are part of behavior.
- Feature changes come in two forms: local assembler options via `setFeatureBits`/`clearFeatureBits`, and module-level ABI metadata via `setModuleFeatureBits`/`clearModuleFeatureBits`.
- Error handling intentionally mirrors GNU assembler compatibility in places, such as accepting `.ent foo,2` while discouraging it through diagnostics.
- The generated matcher include means many instruction-level details are not visible here; this chunk mainly controls directive parsing and feature availability.
