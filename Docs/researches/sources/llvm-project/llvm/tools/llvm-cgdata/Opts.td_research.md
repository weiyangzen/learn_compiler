# Research: sources/llvm-project/llvm/tools/llvm-cgdata/Opts.td

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cgdata/Opts.td`
- Purpose: declarative command-line schema for `llvm-cgdata`.
- Important symbols/configuration: action group defines mutually exclusive `--show`, `--convert`, `--merge`; additional options include `--cgdata-version`, `--skip-trim`, `--output`/`-o`, `--format`/`-f`, and hidden `--indexed-codegen-data-lazy-loading`.
- Dependencies: uses LLVM `OptParser.td` tablegen definitions.
- Integration role: generates `Opts.inc`, which supplies option IDs, string tables, and metadata consumed by the custom `GenericOptTable` in `llvm-cgdata.cpp`.
- Risks and study notes: typo in `generic_group` name (`Genric Options`) is cosmetic but visible in help output; parser semantics such as “one action required” are enforced in C++, not in the `.td` file.
