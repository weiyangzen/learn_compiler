# Research: sources/mold/test/demangle-cpp.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/demangle-cpp.sh`
Purpose: verifies diagnostic demangling heuristics distinguish raw C++ mangled names from Rust-like contexts. Important symbols/config: unresolved `_ZN2ns7versionEv`; first object should report `ns::version()`, second adds `.comment` containing `rustc version x.y.z` and expects different formatting (`ns::versionv` check guards mis-demangling). Dependencies/integration: error-output matching only. Risks/study notes: linker is inferring language context from object metadata; brittle but useful regression coverage.
