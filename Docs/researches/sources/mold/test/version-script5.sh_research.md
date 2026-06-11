# Research: sources/mold/test/version-script5.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script5.sh`
Purpose: checks `extern "C"` blocks in version scripts match unmangled symbols from C++ compilations. Important symbols/config: C++-compiled object defines `foo` and `main`; script exports only `foo`. Dependencies/integration: language-mode pattern scopes. Risks/study notes: useful when mixing C++ compilation with C ABI exports.
