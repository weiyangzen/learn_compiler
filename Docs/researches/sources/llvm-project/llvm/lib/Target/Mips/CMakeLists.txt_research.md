# Research: sources/llvm-project/llvm/lib/Target/Mips/CMakeLists.txt

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/CMakeLists.txt`
- Top-level build wiring for the MIPS target backend. It declares the `Mips` component group, sets `Mips.td` as the TableGen root, and generates most backend artifacts (`*Gen*.inc`) for asm matching/writing, instruction info, DAG/GlobalISel, register banks, disassembly, calling convention, and Exegesis.
- `add_llvm_target(MipsCodeGen ...)` collects the full codegen implementation set, including MIPS16, microMIPS, SelectionDAG, GlobalISel, frame lowering, branch expansion, PIC/call passes, and target machine/object file glue.
- Link dependencies show the backend sits on LLVM `MC`, `CodeGen`, `SelectionDAG`, `GlobalISel`, `TargetParser`, etc., while also depending on sibling MIPS libraries `MipsDesc` and `MipsInfo`.
- Integration role: this is the build entry point that ensures generated decoder/printer/emitter tables stay in sync with `Mips.td`.
- Risk/study note: changes to fixup/decoder/register behavior often require matching TableGen changes here; missing a generated include target can create build-only or link-only failures.
