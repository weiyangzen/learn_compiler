# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/lit.local.cfg

Source group: `group-007058-08301ebe93ae`
Grouped report: `Docs/researches/groups/group-007058-08301ebe93ae_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/lit.local.cfg`

- Purpose: local lit gate that disables this AArch64 `llvm-mca` test directory when the build does not include the AArch64 backend.
- Important symbols/configuration: `if not "AArch64" in config.root.targets: config.unsupported = True`.
- Dependencies: lit configuration object `config`, specifically `config.root.targets`.
- Integration role: prevents false failures in reduced-target LLVM builds.
- Risks: minimal logic, but this only checks target presence, not whether `llvm-mca` itself or a specific CPU model is available.
- Study notes: this file is purely harness control; it explains why all neighboring AArch64 tests can assume AArch64 parsing/model support.
