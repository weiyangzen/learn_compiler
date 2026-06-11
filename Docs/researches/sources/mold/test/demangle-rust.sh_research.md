# Research: sources/mold/test/demangle-rust.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/demangle-rust.sh`
Purpose: checks Rust v0 symbol names are demangled in diagnostics. Important symbols/config: unresolved long `_R...` symbol; expected message contains a human-readable Rust path/closure chain. Dependencies/integration: stderr grep regression for Rust demangler path. Risks/study notes: symbol is intentionally gnarly to cover nested generics/closures.
