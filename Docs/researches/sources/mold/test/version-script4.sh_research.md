# Research: sources/mold/test/version-script4.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script4.sh`
Purpose: tests `extern "C++"` exact-name selection in version scripts. Important symbols/config: C++ object defines global `bar` and namespace `foo::bar`; script exports only `foo::bar`, localizes others. Dependencies/integration: demangled exact-name matching. Risks/study notes: clear C vs C++ namespace disambiguation example.
