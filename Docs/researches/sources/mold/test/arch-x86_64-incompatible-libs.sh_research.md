# Research: sources/mold/test/arch-x86_64-incompatible-libs.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-incompatible-libs.sh`
Verifies incompatible shared libraries, archives, and even linker-script stubs are skipped with diagnostics during `-m32` linking. Runtime then proves the correct 32-bit library was chosen. This is search/error-reporting coverage.
