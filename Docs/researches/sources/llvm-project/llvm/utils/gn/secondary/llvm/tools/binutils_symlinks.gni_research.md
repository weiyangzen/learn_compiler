# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/binutils_symlinks.gni

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/binutils_symlinks.gni`
Purpose: declares opt-in creation of binutils-compatible symlinks. Key symbol: `llvm_install_binutils_symlinks = false`. Integration: imported by tools like `llvm-ar`, `llvm-nm`, `llvm-objdump`, `llvm-readobj`, etc. Risks/study: defaults off, so packaging expectations must not assume GNU-style aliases exist.
