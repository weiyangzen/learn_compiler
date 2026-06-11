# Research: sources/llvm-project/llvm/utils/release/export.sh

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/release/export.sh`
- Purpose: creates source tarballs for a tagged release or snapshot, optionally per subproject, plus metadata files describing release version, RC, and git revision.
- Key symbols/config: `projects` list enumerates subproject exports; `template_file()` expands `$PROJECT/$YYYYMMDD/$GIT_REF/$RELEASE/$RC`; `export_sources()` uses `git archive` for `llvm-project` and optionally downloads `test-suite`.
- Dependencies / risks / study notes: requires a local git checkout, `envsubst`, `xz`, `curl`, `tar`, and GNU grep with `-P`; snapshot mode derives the version from `cmake/Modules/LLVMVersion.cmake`; shell variables and paths are mostly unquoted; the usage text’s subproject filename preview is driven by current shell state and may not show anything useful by default.
