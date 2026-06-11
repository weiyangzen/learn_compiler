# Research: sources/mold/test/many-output-sections.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/many-output-sections.sh`
Purpose: verifies mold tolerates very large numbers of output sections in a shared object. Important symbols/config: 100,000 `.fooN` sections with globals, plus one consumer referring to `foo100000`; link must not emit `too many output sections`. Dependencies/integration: output-section allocator scalability. Risks/study notes: negative assertion targets an internal limit.
