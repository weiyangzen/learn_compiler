# Research: sources/llvm-project/llvm/tools/llvm-objdump/llvm-objdump.cpp

Source group: `group-007208-f82e7f1a6b0c`
Grouped report: `Docs/researches/groups/group-007208-f82e7f1a6b0c_research.md`

## `sources/llvm-project/llvm/tools/llvm-objdump/llvm-objdump.cpp`
- Purpose: main driver and most of the generic implementation for CLI parsing, object/archive dispatch, dumper creation, section/symbol/relocation printing, disassembly orchestration, source interleaving, target setup, Build ID fetching, and frontend compatibility for both `llvm-objdump` and `llvm-otool`.
- Important symbols/configuration:
  - Option plumbing: `CommonOptTable`, `ObjdumpOptTable`, `OtoolOptTable`, `parseObjdumpOptions`, `parseOtoolOptions`, `llvm_objdump_main`.
  - Global runtime state: many file-scope/static or `objdump::` globals (`Disassemble`, `PrintSource`, `Prefix`, `DbgVariables`, `MCPU`, `MAttrs`, Mach-O toggles, etc.).
  - Format dispatch: `createDumper`, `dumpInput`, `dumpObject`, `dumpArchive`.
  - Disassembly core: `DisassemblerTarget`, `PrettyPrinter` hierarchy, `disassembleObject(...)`, relocation helpers, mapping-symbol logic, local-label/BBAddrMap/BTF support.
- Dependencies: nearly every LLVM subsystem relevant to binary inspection: object file readers for multiple formats, MC disassembly/printing, DWARF/BTF/symbolization, debuginfod/build-id fetching, option parsing, target registry, and target-specific parsers like AVR/RISCV.
- Integration role: this is the hub. All other files in the subset either provide generated option metadata or format-/feature-specific helpers that this file calls.
- Risks:
  - Extensive global mutable state means behavior depends on parse order and tool mode.
  - Disassembly path is complex and cross-cuts many features: mapping symbols, mixed ISA mode switching, inline relocations, source rendering, target-local label synthesis, and format-specific exceptions.
  - Some logic is subtle enough to warrant scrutiny, such as RISC-V ISA mapping-symbol target caching, CHPE ARM64EC dual-target switching, and Build ID substitution of a “better” binary than the original input.
- Study notes:
  - Read top-down in layers: CLI parsing, dump dispatch, target setup, then the big `disassembleObject`.
  - The pretty-printer subclasses are where target-specific textual layout lives; `DisassemblerTarget` owns MC components, while `SourcePrinter`/`LiveElementPrinter` add debug overlays.
  - The driver deliberately unifies `objdump` and `otool` into one binary by choosing the option table from `argv[0]` stem.
