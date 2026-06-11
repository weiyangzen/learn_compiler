# Research: sources/mold/third-party/tbb/cmake/compilers/GNU.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/compilers/GNU.cmake`
GCC-oriented compiler settings with ELF/Mach-O export handling, warning policy, assembler-version probing, x86 waitpkg/RTM flags, security hardening, MIPS test workarounds, LTO, and `-fopenmp`. The standout symbol is injected macro `__TBB_GNU_ASM_VERSION`, computed by parsing `gcc -Wa,-v` output. Risk is brittle environment parsing plus aggressive low-level flags that assume relatively modern binutils and CPUs.
