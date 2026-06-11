# Research: sources/llvm-project/llvm/tools/llvm-objdump/OffloadDump.cpp

Source group: `group-007208-f82e7f1a6b0c`
Grouped report: `Docs/researches/groups/group-007208-f82e7f1a6b0c_research.md`

## `sources/llvm-project/llvm/tools/llvm-objdump/OffloadDump.cpp`
- Purpose: implements dumping/extraction of LLVM offloading containers and bundled fat binaries for `--offloading`.
- Important symbols: `getImageName`, `printOffloadBinaryMetadata`, recursive `printBinary`, public entry points `dumpOffloadBinary`, `dumpOffloadBundleFatBinary`, and `dumpOffloadSections`.
- Dependencies: offload object support (`llvm/Object/OffloadBinary.h`, `OffloadBundle.h`), magic sniffing (`identify_magic`), and generic objdump diagnostics (`reportWarning`, `reportError`).
- Integration role: `llvm-objdump.cpp` calls `dumpOffloadBinary(*O, ArchName)` for object files and `dumpOffloadSections(*OB)` when the input itself is an `OffloadBinary`.
- Risks: `dumpOffloadBundleFatBinary` appears to invert its arch filter: `if (!ArchName.empty() && Entry.ID.find(ArchName) != std::string::npos) continue;` skips matching entries even though the comment says only matching entries should be dumped. Nested offload parsing also assumes magic implies at least one inner binary and asserts on violation.
- Study notes: there are two distinct paths here: metadata printing for embedded offload binaries, and code-object extraction from clang-offload-bundler fatbins into standalone files named `<source>.<bundle>.<entry>`.
