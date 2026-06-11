# Research: sources/llvm-project/llvm/tools/llvm-readobj/Opts.td

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/Opts.td`
- Purpose: TableGen source for `llvm-readobj` command-line options and aliases.
- Key symbols/config: helper classes `F`, `FF`, `BB`, `Eq`; grouped option families for ELF, Mach-O, COFF, and XCOFF; important flags include `--all`, `--headers`, `--sort-symbols`, `--string-dump`, `--hex-dump`, and format-specific `--macho-*`, `--codeview`, `--loader-section-*`.
- Integration, risks, study notes: generates `Opts.inc`, which the driver compiles into an `OptTable`. Help text and alias structure live here, but semantic interactions are enforced later in C++, so behavior can drift from the declarative help.
