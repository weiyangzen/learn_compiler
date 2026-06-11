# Research: sources/mold/test/pack-dyn-relocs-android.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/pack-dyn-relocs-android.sh`
Purpose: validates Android-style packed dynamic relocations, with and without RELR split. Important symbols/config: PIE with repeated pointers to `x/y/z`; `llvm-readelf` must show `ANDROID_RELA?` section/tags and optionally `.relr.dyn` with `android+relr`. Dependencies/integration: ABI/binary-tooling-heavy test requiring `llvm-readelf`. Risks/study notes: comments note some architectures show generic “Unknown” relocation names, so the test checks counts/tags instead.
