# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/Inputs/call-site-entry.c

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/Inputs/call-site-entry.c`
Minimal C source for generating Mach-O binaries that contain DWARF call-site entries; `f()` is `optnone` and `main()` calls it once. The regeneration comments are the real payload, especially `-Xclang -disable-llvm-passes` to keep call-site info stable.
