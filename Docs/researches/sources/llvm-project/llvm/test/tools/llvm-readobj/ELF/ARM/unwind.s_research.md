# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/unwind.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/unwind.s`
- Purpose/integration: comprehensive ARM EHABI/unwind dump regression covering inline compact models, extab-backed personalities, generic personalities, raw opcode decoding, reserved/spare opcode display, and operation without `.symtab`.
- Key/risk/study: the file uses `.fnstart/.fnend`, `.personality`, `.save`, `.vsave`, `.pad`, and many `.unwind_raw` opcodes across separate sections; the biggest study value is opcode-to-text mapping and how symbol names/exception tables disappear but structural unwind info survives after `llvm-objcopy --strip-all`.
