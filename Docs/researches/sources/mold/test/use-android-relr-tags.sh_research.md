# Research: sources/mold/test/use-android-relr-tags.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/use-android-relr-tags.sh`
Purpose: validates standard DT_RELR tags vs legacy Android DT_ANDROID_RELR tags under `--use-android-relr-tags`. Important symbols/config: PIE built with `--pack-dyn-relocs=relr`; first output must have standard `RELR/RELRSZ/RELRENT`, second must have raw `0x6fffe000/1/3` tags and no standard tags, third reverts. Dependencies/integration: ELF dynamic-tag ABI compatibility. Risks/study notes: highly tooling/loader relevant.
