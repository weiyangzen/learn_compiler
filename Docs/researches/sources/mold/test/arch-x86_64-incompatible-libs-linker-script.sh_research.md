# Research: sources/mold/test/arch-x86_64-incompatible-libs-linker-script.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-incompatible-libs-linker-script.sh`
Compatibility-search test with linker scripts naming `INPUT(libbar.so)`. A 32-bit consumer with both 32-bit and incompatible 64-bit candidates must still resolve the right library regardless of argument order. This covers search-path filtering through linker scripts.
