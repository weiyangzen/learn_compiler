# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/CMakeLists.txt

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/CMakeLists.txt`
- Purpose: build definition for the `LLVMExegesis` static library and target-specific subdirectories.
- Important configuration:
  - Enables per-target subdirs only if `LLVM_TARGETS_TO_BUILD` contains `X86`, `AArch64`, `PowerPC`, `Mips`, `RISCV`.
  - Links major LLVM codegen/MC/JIT/object components plus optional `pfm` and `rt`.
  - Builds `LLVMExegesis` as `STATIC` and disables linking against `LLVM_DYLIB`.
- Dependencies: optional `LLVM_ENABLE_LIBPFM` + `HAVE_LIBPFM`; optional `HAVE_LIBRT`.
- Integration role: this is the library aggregation point; anything omitted here is invisible to the exegesis library.
- Risks: feature availability is compile-time gated, so runtime behavior differs materially by platform/build flags.
