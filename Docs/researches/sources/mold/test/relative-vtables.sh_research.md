# Research: sources/mold/test/relative-vtables.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/relative-vtables.sh`
Purpose: checks compatibility with Clang’s experimental relative C++ ABI vtables. Important symbols/config: `Base`/`Derived`, `create()`, virtual `name()`; runtime must print `Derived`. Dependencies/integration: host-arch/Clang-only ABI feature coverage. Risks/study notes: important for modern C++ binary compatibility on supported toolchains.
