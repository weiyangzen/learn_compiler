# Research: sources/valgrind/auxprogs/s390-runone

## Purpose
`s390-runone` helps create tiny standalone s390 executables containing a chosen instruction sequence. It is used to debug new instructions or small snippets without navigating full Valgrind superblock generation.

## Important APIs/Data Structures
- Options are `--template`, `--build`, `--insn`, `--arch`, `--cc`, and `--help`.
- `write_template()` emits a C `main()` with two `csch` marker instructions around the test snippet and an inline syscall exit sequence.
- `build_exe()` compiles to assembly, rewrites `main` to `_start`, removes unwanted assembler lines, keeps only code between markers, and statically links without libc startup.

## Control Flow
The script parses options with `Getopt::Long`. Template mode writes either a placeholder or the provided instruction into a marked C file. Build mode compiles the C file with `-S -fno-ident -march=<arch>`, saves the original assembly, strips comments/CFI/out-of-range instructions, renames the entry point, and links with `-static -nodefaultlibs -nostartfiles`.

## Dependencies
It depends on Perl, `Getopt::Long`, `basename`, `mv`, an s390-capable GCC-compatible compiler, assembler/linker support for the selected architecture, and Linux s390 syscall conventions.

## Integration Points
The produced executable is a minimal repro artifact for VEX s390 instruction work. It can be run under Valgrind to inspect or validate translation of exactly the marked instruction sequence.

## Risks
- Assembly filtering is regex-based and assumes GCC assembly output shape.
- The marker instruction `csch` must not appear unintentionally in the snippet.
- The generated program exits via raw syscall registers, so it is s390/Linux-specific.
- Build mode overwrites `<base>.s` and `<base>` in the current directory.

## Test/Build Signals
Template mode should produce the documented C skeleton. Build mode should create a static executable whose `objdump -d` contains only the selected sequence plus exit syscall code under `_start`.
