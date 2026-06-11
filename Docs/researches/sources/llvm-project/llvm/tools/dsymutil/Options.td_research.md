# Research: sources/llvm-project/llvm/tools/dsymutil/Options.td

Source group: `group-007196-360d3529e5fc`
Grouped report: `Docs/researches/groups/group-007196-360d3529e5fc_research.md`

## `sources/llvm-project/llvm/tools/dsymutil/Options.td`
- Purpose: TableGen source for dsymutil CLI option definitions and help text.
- Important configuration: flags for verification, output mode, architecture filtering, linker selection, reproducer mode, remarks format, Swift module handling, embedded resources, allow/disallow filters, codesigning, and Mach-O overflow override.
- Dependencies: LLVM option parser TableGen schema via `OptParser.td`.
- Integration role: generates `Options.inc`, which `dsymutil.cpp` uses to build the `GenericOptTable` and map CLI arguments into `DsymutilOptions`/`LinkOptions`.
- Risks: several options have coupled semantics enforced later in code, not here; help text is the main source of user-facing contract, including unsupported-but-allowed behavior like `--flat` and invalid Mach-O overflow output.
- Study notes: good map from user-facing switches to `LinkOptions` fields. New functionality in this subset includes `--embed-resource`, `--allow/--disallow`, `--codesign`, and `--allow-section-header-offset-overflow`.
