# Research: sources/llvm-project/llvm/tools/llvm-ml/llvm-ml.cpp

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-ml/llvm-ml.cpp`
- Purpose: driver for a MASM-compatible assembler frontend; handles option parsing, target setup, source/include configuration, assembly parsing, optional lex-only mode, and emission of assembly/object/null output.
- Important symbols/config: `MLOptTable` builds from generated `Opts.inc`; `GetTriple()` infers default bitness from executable name (`ml64` -> 64-bit); `AsLexInput()` configures MASM-specific lexer modes; `AssembleInput()` sets timestamps, builds `MCMasmParser`, target parser, lexer modes, and preprocessor-style macro definitions; `llvm_ml_main()` wires file discovery, unsupported-option warnings, `INCLUDE` env var handling, output streamer selection, and COFF `@feat.00` emission for SafeSEH.
- Dependencies: extensive MC stack (`MCAsmParser`, `MCTargetAsmParser`, `MCStreamer`, `MCObjectStreamer`, `MCInstPrinter`, `MCCodeEmitter`, `MCAsmBackend`), LLVM driver/option libraries, `Process::GetEnv`, and filesystem helpers.
- Integration role: front-end executable for MASM-like assembly, supporting object emission, pretty-printed assembly, null/syntax-only mode, and lex-only diagnostics.
- Risks: some time conversion paths use `gmtime` / `localtime`, explicitly noted as not thread-safe. Unsupported options only warn, which preserves compatibility syntax but may hide missing behavior. Input-file disambiguation treats non-file positional arguments as probable option typos.
- Study notes: unlike `llvm-mca`, this driver uses LLVM’s generated `*_main` pattern rather than a literal `main()`, and it sets `MCOptions.AssemblyLanguage = "masm"` plus MASM-specific lexer/parser flags throughout.
