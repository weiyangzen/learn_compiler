# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrExtension.td

Source group: `group-006622-2de9527bb29f`
Grouped report: `Docs/researches/groups/group-006622-2de9527bb29f_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrExtension.td`
- Purpose: defines sign-extension and zero-extension instructions plus related pattern mappings for x86 integer widening.
- Important symbols/config: includes classic accumulator widening ops (`CBW`, `CWDE`, `CDQE`, `CWD`, `CDQ`, `CQO`) and the `MOVSX*`/`MOVZX*` families across sizes. Some records are `isCodeGenOnly` + `ForceDisassemble` to support encodings that are not intended for normal selection.
- Dependencies: uses register/memory classes, load fragments such as `sextloadi32i8` and `zextloadi64i16`, and `SUBREG_TO_REG`/`MOV32rr` patterns for 64-bit zext materialization.
- Integration role: provides canonical pattern-selected extensions for 32/64-bit codegen while also exposing extra decode-only encodings needed by the disassembler.
- Risks: x86-64 high 8-bit register handling is subtle; `_NOREX` variants exist specifically to preserve access to `h` registers, while `MOVSX64rr8` explicitly cannot. The comments around 32->64 zext show that implicit zeroing is preferred but not always legal.
- Study notes: separate “real selection patterns” from “decode-only oddities”; the bottom `Pat` rules explain the backend’s preferred 64-bit zero-extension strategy better than the instruction list alone.
