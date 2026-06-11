# Research: sources/llvm-project/llvm/tools/llvm-ml/CMakeLists.txt

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-ml/CMakeLists.txt`
- Purpose: build script for the MASM-compatible `llvm-ml` tool and its option-table generation.
- Important symbols/config: links parser/disassembler/MC/Option/Support/TargetParser components; `tablegen(LLVM Opts.inc -gen-opt-parser-defs)` generates parser definitions from `Opts.td`; `add_llvm_tool_symlink(llvm-ml64 llvm-ml)` installs the 64-bit alias.
- Dependencies: target-wide asm parsers/disassemblers plus generated `Opts.inc`.
- Integration role: defines both the executable and its `ml64` frontend alias, which affects default bitness in `llvm-ml.cpp`.
- Risks: option-table generation is a hard build dependency via `MLTableGen`.
- Study notes: the `GENERATE_DRIVER` flag means this tool is wired into LLVM’s driver entrypoint mechanism rather than using a raw `main()`.
