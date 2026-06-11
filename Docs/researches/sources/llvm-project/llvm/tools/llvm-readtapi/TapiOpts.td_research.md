# Research: sources/llvm-project/llvm/tools/llvm-readtapi/TapiOpts.td

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-readtapi/TapiOpts.td`
- Purpose: TableGen schema for `llvm-readtapi` CLI options.
- Key symbols/config: action-group commands `compare`, `merge`, `extract`, `remove`, `stubify`; generic I/O flags like `-o`, `--filetype`, `--arch`, `--compact`; stubify flags `--delete-input`, `--delete-private-libraries`, `-t`; compare flag `--ignore-arch`.
- Integration, risks, study notes: compiled into `TapiOpts.inc` by CMake. The action-group structure matches the driver’s “exactly one top-level action” enforcement.
