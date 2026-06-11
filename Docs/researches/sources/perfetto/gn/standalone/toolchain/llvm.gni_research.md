# Research: sources/perfetto/gn/standalone/toolchain/llvm.gni

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/toolchain/llvm.gni`
- Declares `is_hermetic_clang`, `non_hermetic_clang_stdlib`, and exports tool paths like `linux_clang_bin`, `linux_llvm_objcopy`, `win_clang_bin`, `mac_clangrt_dir` depending on host OS and hermetic/system compiler choice.
- Integration binds the abstract toolchain logic in `toolchain/BUILD.gn` to concrete LLVM installations. Risks: system-clang probing uses exec scripts, Windows assumes PATH or checked-in LLVM, and comments indicate some override/manual setup paths.
