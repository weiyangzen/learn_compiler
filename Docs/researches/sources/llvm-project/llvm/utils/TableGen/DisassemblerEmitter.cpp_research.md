# Research: sources/llvm-project/llvm/utils/TableGen/DisassemblerEmitter.cpp

Source group: `group-007281-aceabbfa3d1b`
Grouped report: `Docs/researches/groups/group-007281-aceabbfa3d1b_research.md`

## `sources/llvm-project/llvm/utils/TableGen/DisassemblerEmitter.cpp`
- Purpose: top-level dispatcher for disassembler generation. It selects the backend strategy based on target name.
- Control flow:
  - Emits a source-file header using `CodeGenTarget`.
  - `X86` path uses custom `DisassemblerTables` plus `RecognizableInstr::processInstr`; if `Tables.hasConflicts()`, it reports `Primary decode conflict` and returns.
  - `WebAssembly` path uses `emitWebAssemblyDisassemblerTables` because opcode structure is variable-length and incompatible with the generic fixed-length decoder assumptions.
  - All other targets fall through to generic `EmitDecoder`.
- Integration role: registers the `gen-disassembler` TableGen backend and the option category `DisassemblerEmitterCat`, which `DecoderEmitter.cpp` also uses for CLI knobs.
- Dependencies: X86-specific table machinery, WebAssembly emitter, `TableGenBackends.h`, and generic `EmitDecoder`.
- Risks/study notes:
  - This file is mostly routing glue; the large X86 comment is operational documentation for conflict debugging, not executable logic.
  - Behavior differences are target-name string based, so backend selection is explicit and centralized here.
