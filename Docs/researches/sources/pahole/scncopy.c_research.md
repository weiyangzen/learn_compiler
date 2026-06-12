# Research: sources/pahole/scncopy.c

## Purpose
`scncopy.c` implements `scncopy`, a small ELF utility that copies selected sections, or all sections, from an input ELF file into a new output ELF file. It is a section-level extraction/copy front end over libelf and the local `elfcreator` abstraction.

## Important APIs/Data Structures
The main helper is `should_copy_scn(Elf *elf, GElf_Shdr *shdr, struct strlist *scns)`, which resolves section names via `elf_getshdrstrndx()` and `elf_strptr()` and checks them against a `strlist`. `main()` manages `Elf`, `Elf_Scn`, `GElf_Shdr`, file descriptors, and an `ElfCreator *ctor`.

## Control Flow
Argument parsing is manual. `-a` copies all sections, repeated `-s SECTION` entries add names to the copy list, `-o OUTFILE` sets the destination, and the final positional argument is the input. The program opens the input, initializes libelf, validates `ELF_K_ELF`, creates an output creator with `elfcreator_begin()`, iterates sections with `elf_nextscn()`, filters by name unless `-a` is set, copies chosen sections, and finalizes with `elfcreator_end()`.

## Dependencies
The source depends on libelf/GElf (`gelf.h`, `elf_begin`, `gelf_getshdr`, etc.), POSIX file APIs, `elfcreator.h`, and `dutil.h` for `struct strlist` helpers.

## Integration Points
The RPM spec includes `scncopy` as a shipped dwarves utility. It can be used by scripts or developers needing a reduced ELF artifact that preserves selected sections relevant to debug/BTF workflows.

## Risks
The usage error text still says `pjoc` in some paths, which can confuse users. `sections = strlist__new(false)` is not checked for allocation failure. The input file descriptor and libelf descriptor are not explicitly closed on the successful path after `elfcreator_end()`, relying on process exit. No validation enforces that either `-a` or at least one `-s` was supplied.

## Test/Build Signals
Build requires libelf and the local `elfcreator` API. A smoke test is copying a known section, for example `scncopy -s .BTF -o out.o in.o`, then inspecting output sections with an ELF tool.
