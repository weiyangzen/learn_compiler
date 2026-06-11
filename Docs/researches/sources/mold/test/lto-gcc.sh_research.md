# Research: sources/mold/test/lto-gcc.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/lto-gcc.sh`
Purpose: broad GCC LTO coverage including normal, FAT objects, and `-fno-use-linker-plugin`. Important symbols/config: `exe1` runs hello, verbose link of FAT object must show `-fwpa`, and fallback mode `exe3` also runs. Dependencies/integration: tests plugin discovery and driver option forwarding. Risks/study notes: helpful for understanding slim vs fat GCC LTO object handling.
