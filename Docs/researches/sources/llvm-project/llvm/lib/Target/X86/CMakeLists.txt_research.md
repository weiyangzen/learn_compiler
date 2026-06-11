# Research: sources/llvm-project/llvm/lib/Target/X86/CMakeLists.txt

Source group: `group-006609-b94c37f28f75`
Grouped report: `Docs/researches/groups/group-006609-b94c37f28f75_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/CMakeLists.txt`
- Purpose: defines the X86 LLVM target component, its generated files, compilation units, subdirectories, and link dependencies.
- TableGen configuration is central: it generates asm matcher/writer files, calling convention info, DAG/GI selectors, disassembler tables, instruction mapping, instruction/register/subtarget metadata, fold tables, and GlobalISel combiners. `X86AsmParser.cpp` directly includes `X86GenAsmMatcher.inc` and `X86GenInstrMapping.inc`, so this file is part of that parser’s build contract.
- `add_public_tablegen_target(X86CommonTableGen)` exposes shared generated artifacts for downstream X86 subcomponents.
- `sources` enumerates the core codegen implementation for the `X86CodeGen` target library, including lowering, scheduling, mitigation, register info, machine info, and GlobalISel pieces. This establishes where asm parser output ultimately integrates in the backend stack.
- `add_llvm_target(X86CodeGen ...)` links against broad LLVM subsystems plus X86-specific `X86Desc` and `X86Info`, showing that X86 backend codegen depends on both generic codegen/MC layers and target-description libraries.
- `add_subdirectory(AsmParser)` confirms the parser lives as a dedicated subcomponent under this target; sibling directories (`Disassembler`, `MCA`, `MCTargetDesc`, `TargetInfo`) indicate the expected split between parsing, decoding, description, and target registration.
- Risk/study note: build correctness for parser features depends on corresponding TableGen outputs being regenerated when `X86.td` changes. Missing or stale generated matcher/mapping files would directly break parsing or instruction post-processing behavior.
