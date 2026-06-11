# Research: sources/llvm-project/llvm/utils/crosstool/ARM/build-install-linux.sh

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/crosstool/ARM/build-install-linux.sh`
Purpose: Historical end-to-end builder for a Linux/x86_64 to Linux/ARM LLVM/LLVM-GCC cross toolchain using tarball snapshots and a CodeSourcery sysroot/binutils. Key configuration is a long set of `readonly` paths (`INSTALL_ROOT`, `SCRATCH_ROOT`, `CROSS_TARGET`, `LLVM*_PKG`, `SYSROOT`) plus staged `installCodeSourcery`, `installLLVM`, and `installLLVMGCC`; integration is with old autotools builds and system `sudo`. Risks are high: obsolete URLs/revisions, unquoted shell vars, mutable system installs, and assumptions about legacy LLVM-GCC workflows.
